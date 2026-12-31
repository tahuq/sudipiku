# qozix

qozix is a Python utility that inspects TOML files for dupetable checkup issues and returns a precise exit code.

qozix - dupetable checkup for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

It is easy to assume this is solved. It is not: integers are 64-bit, so larger values must be strings, while arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m qozix sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys.

## Sample output

```
qozix [note] table #1: integers are 64-bit, so larger values must be strings
qozix [note] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
qozix [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
qozix [note] table #4: dotted keys and table headers can define the same table in c
qozix [note] table #5: local date-times carry no offset and are easy to misread as 
qozix [note] table #6: a table cannot be defined twice, even with the same keys
qozix [repair] table #7: integers are 64-bit, so larger values must be strings
qozix [note] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
qozix [pass] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qozix only handles dupetable checkup for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
