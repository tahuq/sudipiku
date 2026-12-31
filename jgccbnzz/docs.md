# wohow

wohow is a Python utility that inspects TLS certificates for pskid tally issues and returns a precise exit code.

wohow - pskid tally for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wohow sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, wildcards cover exactly one label, not sub-subdomains.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
wohow [repair] certificate #1: clock skew on a client makes a fresh certificate look not-ye
wohow [note] certificate #2: wildcards cover exactly one label, not sub-subdomains
wohow [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
wohow [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
wohow [note] certificate #5: intermediate certificates must be sent by the server; client
wohow [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
wohow [note] certificate #7: clock skew on a client makes a fresh certificate look not-ye
wohow [note] certificate #8: wildcards cover exactly one label, not sub-subdomains
wohow [repair] certificate #9: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
