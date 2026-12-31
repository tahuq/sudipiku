# kuxax

I wrote kuxax after the third time rcptto inventory in email addresses and headers broke a release; it is one Python file.

kuxax - rcptto inventory for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m kuxax sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
kuxax [pass] address #1: header lines must be folded under 998 characters
kuxax [pass] address #2: a valid syntax says nothing about whether the mailbox exists
kuxax [pass] address #3: plus addressing (user+tag) is supported by many providers bu
kuxax [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
kuxax [repair] address #5: display names with commas must be quoted
kuxax [pass] address #6: the local part is case-sensitive by spec but almost never in
kuxax [repair] address #7: header lines must be folded under 998 characters
kuxax [note] address #8: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

kuxax only handles rcptto inventory for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
