# grep

A GNU `grep` clone written in [qdx](https://github.com/qdx-lang/qdx), with SIMD literal prefiltering, a linear-time NFA and byte-class DFA regex engine, and optional `--gitignore`, `--smart-case`, `--hidden` and `--max-depth` flags. Its `regex/` and `search/` directories can also be used as libraries (`@grep/regex`, `@grep/search`).

## Build and test

```sh
qdx build . -o build/grep
qdx test
```

## Usage

```sh
./build/grep -rnF "u8x32" ../qdx/compiler
./build/grep -rnE "fn [a-z_]+\(" ../qdx/compiler
./build/grep -roE "u8x32|u64x4" ../qdx/std/bytes
./build/grep -n -C 2 --color=always "u8x32_splat" ../qdx/std/bytes/bytes.qdx
./build/grep -rnS --gitignore --include="*.qdx" --max-depth=2 "memmem" .
```

The default pattern mode is extended regular expressions (`-E`), with `-F` for fixed literal strings. Multiple patterns can be given with `-e` or read one per line from a file with `-f`. Supported options: `-E`, `-F`, `-e`, `-f`, `-i`, `-S`/`--smart-case`, `-v`, `-w`, `-x`, `-n`, `-H`, `-h`, `-c`, `-l`, `-L`, `-o`, `-q`, `-s`, `-m`, `-A`, `-B`, `-C`, `-r`/`-R`, `-a`, `-I`, `--binary-files`, `--color`, `--gitignore`, `--hidden`, `--max-depth`, `--include`, `--exclude`, `--exclude-dir`. Run `./build/grep --help` for the full option list.

Exit status matches GNU `grep`: `0` when one or more lines match (or when `-q` stops on a first match), `1` when nothing matches, and `2` on an error (invalid flag, invalid pattern, or unreadable file).

## How it searches

Regular expressions are compiled to a Thompson NFA and, when the pattern has no word-boundary anchors (`\b`/`\B`) and fits within 256 states, to a flat byte-class DFA. Backreferences (`\1`) and lookaround are omitted so matching always runs in linear time.

Before running the regex engine, required literals or small start-byte sets are extracted from the pattern and scanned across raw 128 KiB streaming chunks with `u8x32` SIMD (`memmem`, `memchr2`, `memchr3`). Exact literal patterns run directly on the SIMD path without invoking the regex engine. Files whose first 8 KiB contain a NUL byte are treated as binary (reported unless `-a`, `-I` or `--gitignore` is set).

## Not there yet

- Multithreaded directory walking (waits for parallelism in `qdx`).
- TTY detection for `--color=auto` (currently defaults to no color unless `--color=always` is given).
- Teddy multi-literal SIMD prefiltering for small alternations.
