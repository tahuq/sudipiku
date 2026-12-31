# dakan

dakan checks TLS certificates for kyber hotspot problems and prints a short, stable report you can diff in CI.

dakan - kyber hotspot for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Running it

```sh
python -m dakan sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
dakan [pass] certificate #1: clock skew on a client makes a fresh certificate look not-ye
dakan [note] certificate #2: PEM bundles can hold certificates in any order, but servers 
dakan [repair] certificate #3: intermediate certificates must be sent by the server; client
dakan [repair] certificate #4: wildcards cover exactly one label, not sub-subdomains
dakan [note] certificate #5: the subject CN is ignored by modern clients when a SAN exten
dakan [pass] certificate #6: public certificate lifetimes are capped and keep getting sho
dakan [repair] certificate #7: clock skew on a client makes a fresh certificate look not-ye
dakan [pass] certificate #8: PEM bundles can hold certificates in any order, but servers 
dakan [pass] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
