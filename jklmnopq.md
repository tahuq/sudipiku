# pizor

I wrote pizor after the third time mailfrom lineage in email addresses and headers broke a release; it is one Python file.

pizor - mailfrom lineage for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pizor sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## What it catches

- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters.

## Sample output

```
pizor [repair] address #1: the local part is case-sensitive by spec but almost never in
pizor [pass] address #2: plus addressing (user+tag) is supported by many providers bu
pizor [pass] address #3: display names with commas must be quoted
pizor [note] address #4: internationalized addresses need SMTPUTF8 support end to end
pizor [note] address #5: a valid syntax says nothing about whether the mailbox exists
pizor [pass] address #6: header lines must be folded under 998 characters
pizor [repair] address #7: the local part is case-sensitive by spec but almost never in
pizor [repair] address #8: plus addressing (user+tag) is supported by many providers bu
pizor [repair] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
