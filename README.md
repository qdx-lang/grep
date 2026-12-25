# `grep` — Fast, Linear-Time Search in `qdx`

Status: draft. Targets `x86_64-linux` and `x86_64-windows` using only the `qdx` standard library (`std`).

`grep` is a drop-in GNU `grep` clone written in [qdx](https://github.com/qdx-lang/qdx), powered by a ripgrep-inspired AVX2 SIMD prefilter and linear-time (`O(n)`) NFA/Lazy-DFA regex engine, and extended with optional ripgrep ergonomics (`--gitignore`, `--smart-case`, `--hidden`). Its `regex/` and `search/` submodules are exposed as reusable `qdx` libraries.

## Goals and scope

- **GNU `grep` drop-in compatibility.** Standard flags, output formatting, and exit status semantics (`0` match, `1` no match, `2` error) match GNU `grep`, following the same hybrid philosophy as [time](../time/README.md).
- **Ripgrep-class single-core speed.** Uses `qdx`'s `u8x32` AVX2 SIMD primitives (`std/arch/simd`, `std/bytes`) to scan raw byte buffers at 32 bytes per step, touching line boundaries and the regex engine only on candidate hits.
- **Guaranteed linear time (`O(n)`).** No backtracking engine; pathological patterns (ReDoS) are impossible by construction.
- **Reusable library core.** Any `qdx` program can `qdx add grep <path>` and import `@grep/regex` and `@grep/search` without pulling in CLI code (since `qdx` compiles only declarations reachable from `main`).
- **Cross-platform via `std`.** Runs on both `x86_64-linux` and `x86_64-windows` with zero external dependencies and no platform-specific raw syscalls in the core.

### Out of scope

- **PCRE backreferences (`\1`) and lookaround (`(?=...)`, `(?<=...)`).** These require backtracking and break the linear-time guarantee.
- **Compressed archive search (`-z` / gzip / zstd).** Deferred until decompression lands in `std`.
- **Multithreaded directory walking (Phase 1–4).** `qdx` is currently single-threaded; Phase 1–4 focuses on saturating single-core throughput (benchmarked fairly against GNU `grep` and `rg -j1`). Parallel directory traversal plugs in cleanly once `qdx` parallelism (`P1`) lands.

## Repository layout

```text
grep/
├── README.md
├── lefthook.yml
├── main.qdx            CLI entrypoint, exit codes, and orchestration
├── cli/                GNU grep + rg-extension flag parser and help text
├── regex/              public @grep/regex library
│   ├── ast.qdx         regex syntax parser (ERE + character classes + shorthand)
│   ├── hir.qdx         desugaring, ASCII/UTF-8 case folding, literal extraction
│   ├── nfa.qdx         Thompson NFA compiler and bounded-memory pike/NFA matcher
│   └── dfa.qdx         Lazy DFA with state-cache budget and NFA fallback
├── search/             public @grep/search library
│   ├── simd.qdx        u8x32 AVX2 memchr, memchr2, memchr3, memmem, and Teddy
│   ├── prefilter.qdx   automatic prefilter selection from extracted literals
│   ├── line.qdx        line-oriented buffer scanner, binary check, and context ring
│   └── stream.qdx      streaming chunk reader with line-aligned rollover
├── walk/               recursive directory walker, symlink handling, and globs
├── ignore/             hierarchical .gitignore / .ignore matcher (--gitignore)
└── output/             buffered writer, filename/line-number formatting, ANSI color
```

The module graph is strictly acyclic: `main` -> `cli`, `walk`, `ignore`, `output`, `search`, `regex`; `search` -> `regex` (and `std/bytes`, `std/arch/simd`); `regex` has zero dependencies outside `std`.

## Regex engine (`@grep/regex`)

### Supported syntax

The default mode is Extended Regular Expressions (`-E` behavior, with `-F` for fixed literal strings). Supported constructs:

- **Atoms:** literals, `.` (any byte except `\n`), escapes (`\\`, `\.`, `\n`, `\t`, `\r`, `\xHH`).
- **Character classes:** `[abc]`, `[a-z]`, `[^...]`, POSIX classes (`[:digit:]`, `[:alpha:]`, `[:alnum:]`, `[:space:]`, `[:xdigit:]`), shorthands (`\d`, `\D`, `\w`, `\W`, `\s`, `\S`).
- **Quantifiers:** `*`, `+`, `?`, `{m}`, `{m,}`, `{m,n}` (and non-greedy `*?`, `+?`, `??` for `-o` match extraction).
- **Grouping & alternation:** `(...)`, `(?:...)`, `a|b`.
- **Anchors & boundaries:** `^`, `$`, `\b`, `\B` (plus `-w` wrapping as `\b(?:pattern)\b` and `-x` wrapping as `^(?:pattern)$`).
- **Case insensitivity (`-i` / `--smart-case`):** ASCII case folding directly in HIR character classes (and UTF-8 awareness where needed).

### Compilation and execution pipeline

1. **Parse (`ast.qdx`):** Produces a typed regex AST with clear syntax error positions (exit code `2` on invalid pattern).
2. **Lower (`hir.qdx`):** Expands `{m,n}` bounded repetitions, resolves shorthands and `-i` case folding into sorted byte-range classes, and runs **literal extraction** to find required prefix, suffix, or inner literal sets for the prefilter.
3. **Thompson NFA (`nfa.qdx`):** Compiles HIR into a flat `Vec[State]` instruction array (byte range, split, epsilon, assertion, match). Used directly for small/complex patterns and as the fallback when the Lazy DFA cache fills.
4. **Lazy DFA (`dfa.qdx`):** Determinizes NFA state subsets on demand as bytes are scanned, caching transitions in a flat table capped by a fixed memory budget (e.g. 2 MiB). If the cache fills (high state explosion), it flushes once or falls back cleanly to the NFA without ever blowing up memory or time.

## SIMD prefiltering and line scanning (`@grep/search`)

Most real-world `grep` runs spend >95% of their time skipping bytes that cannot match. Following ripgrep's architecture:

### 1. Literal extraction and prefilter selection

From the HIR (or `-F` literal list), `prefilter.qdx` picks the fastest SIMD strategy:

| Pattern shape | Prefilter strategy |
| :--- | :--- |
| Single byte (`a`) | `memchr` (`u8x32` `cmpeq` + `movemask`) |
| 2–3 distinct start bytes (`[aA]`, `x\|y\|z`) | `memchr2` / `memchr3` (2–3 `cmpeq` OR'd per 32-byte load) |
| Single literal string (`fn main`) | Rare-byte pair SIMD `memmem` (first byte + rarest byte in needle, verified with `u8x32` `starts_at`) |
| Small set of literals (2–64 needles, e.g. `foo\|bar\|baz`) | Teddy-style 4-bit nibble SIMD mask (`u8x32` shuffle/lookup) |
| No useful literal (e.g. `^[0-9]+$`) | Direct Lazy DFA scan over the buffer |

### 2. Candidate-first line scanning

Instead of splitting the entire input into `List[string]` lines (which allocates per line and destroys throughput):

1. Scan the raw `bytes` buffer directly with the prefilter (or Lazy DFA).
2. Only when a candidate match occurs at byte offset `pos`:
   - Find the start of the line by scanning backwards from `pos` to the previous `\n` (or buffer start).
   - Find the end of the line by scanning forwards from `pos` with SIMD `index_of_byte('\n', pos)`.
   - Verify the full pattern on `buf.slice(line_start, line_end)` (skipped completely for pure `-F` / exact literal matches!).
3. Maintain line numbers (`-n`) by counting `\n` bytes between the previous hit and `line_start` using a SIMD `\n` counter (`u8x32` `cmpeq('\n')` + `popcount`), so non-matching regions never allocate or branch per line.
4. For `-v` (invert match) or `-A`/`-B`/`-C` (context), advance line-by-line with a small ring buffer of line offsets (zero copies of line bytes).

### 3. Binary detection and streaming I/O

- **Binary files:** Check the first 8 KiB of each file for `0x00` using SIMD `index_of_byte(0, 0)`. Default behavior matches GNU `grep` (`Binary file <path> matches`, or skip silently under `--gitignore` / `-I`, controllable via `--binary-files=binary|without-match|text` and `-a`).
- **Memory model:** Each file is processed inside its own `region { ... }` so temporary buffers and per-file state are reclaimed immediately when moving to the next file.
- **Streaming:** Stdin and files larger than a threshold (e.g. 1 MiB) are read in fixed chunks (e.g. 256 KiB) with tail-line rollover so memory stays `O(chunk_size)` even on multi-gigabyte logs.

## CLI contract

### GNU `grep` flags

| Flag | Meaning |
| :--- | :--- |
| `-E`, `--extended-regexp` | Interpret pattern as ERE (default) |
| `-F`, `--fixed-strings` | Interpret pattern as literal fixed string(s) |
| `-i`, `--ignore-case` | Case-insensitive matching |
| `-v`, `--invert-match` | Select non-matching lines |
| `-w`, `--word-regexp` | Match only whole words |
| `-x`, `--line-regexp` | Match only whole lines |
| `-n`, `--line-number` | Prefix output with 1-based line number |
| `-H`, `--with-filename` | Always print filename (default for >1 file or `-r`) |
| `-h`, `--no-filename` | Suppress filename prefix |
| `-c`, `--count` | Print only count of matching lines per file |
| `-l`, `--files-with-matches` | Print only names of files with matches (stops at first hit) |
| `-L`, `--files-without-match` | Print only names of files with no matches |
| `-o`, `--only-matching` | Print only the matched non-empty parts, one per line |
| `-q`, `--quiet`, `--silent` | Suppress output; exit 0 immediately on first match |
| `-s`, `--no-messages` | Suppress file-not-found / unreadable error messages |
| `-m N`, `--max-count=N` | Stop reading a file after `N` matching lines |
| `-A N`, `-B N`, `-C N` | Print `N` lines of after / before / around context |
| `-r`, `-R`, `--recursive` | Recursively search directories (`-R` follows symlinks) |
| `-e PAT`, `-f FILE` | Multiple patterns / read patterns from file |
| `--include=GLOB`, `--exclude=GLOB`, `--exclude-dir=GLOB` | Glob filters for recursive search |
| `-a`, `-I`, `--binary-files=TYPE` | Binary file handling |
| `--color[=auto\|always\|never]` | Highlight matching spans (default `auto`: color on TTY) |

### Ripgrep-inspired extensions

| Flag | Meaning |
| :--- | :--- |
| `-S`, `--smart-case` | Case-insensitive if pattern is all lowercase, sensitive otherwise |
| `--gitignore` | Respect `.gitignore` / `.ignore` rules and skip hidden/binary files |
| `--hidden` | Include hidden files/directories when `--gitignore` is active |
| `--max-depth=N` | Limit directory recursion depth |

### Exit status (GNU `grep` contract)

- `0`: One or more lines were selected (and no fatal error, or `-q` matched).
- `1`: No lines were selected (and no error occurred).
- `2`: Error occurred (invalid flag, invalid regex, unreadable file, I/O error).

## Benchmarking and verification

Performance is tracked directly with `../time/build/time compare` against GNU `grep` and `rg -j1` across five workloads:

1. **Fixed literal (`-F`):** Rare and common strings on large source trees and 100 MiB logs.
2. **Case-insensitive literal (`-F -i`):** Tests SIMD `memchr2` / ASCII case-folding prefilter.
3. **Alternation (`foo|bar|baz`):** Tests multi-literal prefilter + Lazy DFA.
4. **Regex with literal prefix (`fn [a-z_]+\(`):** Tests HIR literal extraction + SIMD jump + DFA verify.
5. **No-literal regex (`^[0-9]{4}-[0-9]{2}-[0-9]{2}`):** Tests raw Lazy DFA throughput.

Correctness is verified with:
- Unit tests (`qdx test .`) on every module (`ast`, `hir`, `nfa`, `dfa`, `simd`, `line`, `ignore`, `cli`).
- Differential tests comparing stdout and exit status against GNU `grep` on edge cases (empty lines, missing trailing newline, binary files, `-v`/`-c`/`-l`/`-o`/`-A`/`-B`/`-C`, exit code `0`/`1`/`2`).

## Order of work

1. **Phase 1 — SIMD literal engine and core CLI.** `search/simd.qdx` (`memchr`, `memchr2`, `memchr3`, `memmem`), `search/line.qdx`, `search/stream.qdx`, `walk/`, `cli/`, `output/`. Full `-F` support with `-i`, `-v`, `-w`, `-x`, `-n`, `-H`/`-h`, `-c`, `-l`/`-L`, `-q`, `-s`, `-m`, `-r`, binary detection, and GNU exit codes.
2. **Phase 2 — Regex AST, HIR, and Thompson NFA.** `regex/ast.qdx`, `regex/hir.qdx`, `regex/nfa.qdx`, literal extraction (`search/prefilter.qdx`), `-E`, `-o`, `-e`, `-f`.
3. **Phase 3 — Lazy DFA, multi-literal prefilter, context, and color.** `regex/dfa.qdx`, Teddy multi-literal SIMD, `-A`/`-B`/`-C` context ring buffer, `--color=auto|always|never`.
4. **Phase 4 — Ripgrep extensions and benchmarks.** `ignore/` (`--gitignore`, `--hidden`, `--max-depth`, `--include`/`--exclude`), `-S`/`--smart-case`, differential GNU test suite, and `time compare` benchmarks against GNU `grep` and `rg -j1`.
5. **Phase 5 — Parallel walker (post-`P1`).** Multi-core directory traversal once `qdx` multithreading (`P1`) is available.
