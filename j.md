# laxeh

laxeh is a Python utility that inspects TOML files for nestedarr ranking issues and returns a precise exit code.

laxeh - nestedarr ranking for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

It is easy to assume this is solved. It is not: a table cannot be defined twice, even with the same keys, while arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m laxeh sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
laxeh [note] table #1: a table cannot be defined twice, even with the same keys
laxeh [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
laxeh [pass] table #3: integers are 64-bit, so larger values must be strings
laxeh [pass] table #4: inline tables cannot span multiple lines in TOML 1.0
laxeh [pass] table #5: local date-times carry no offset and are easy to misread as 
laxeh [repair] table #6: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

laxeh only handles nestedarr ranking for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
