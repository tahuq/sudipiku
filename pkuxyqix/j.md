# xaqix

I wrote xaqix after the third time references sample in email addresses and headers broke a release; it is one Python file.

xaqix - references sample for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xaqix sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, a valid syntax says nothing about whether the mailbox exists.

## What it catches

- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted.

## Sample output

```
xaqix [note] address #1: internationalized addresses need SMTPUTF8 support end to end
xaqix [repair] address #2: a valid syntax says nothing about whether the mailbox exists
xaqix [repair] address #3: header lines must be folded under 998 characters
xaqix [pass] address #4: plus addressing (user+tag) is supported by many providers bu
xaqix [pass] address #5: the local part is case-sensitive by spec but almost never in
xaqix [repair] address #6: display names with commas must be quoted
xaqix [repair] address #7: internationalized addresses need SMTPUTF8 support end to end
xaqix [repair] address #8: a valid syntax says nothing about whether the mailbox exists
xaqix [note] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
