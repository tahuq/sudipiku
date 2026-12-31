# kofin

kofin checks dates and durations for lunar ranking problems and prints a short, stable report you can diff in CI.

kofin - lunar ranking for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Getting it

```sh
npm install github:tahuq/sudipiku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kofin sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Epoch timestamps can be seconds, milliseconds or microseconds. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year.

## Sample output

```
kofin [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
kofin [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
kofin [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
kofin [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
kofin [note] timestamp #5: adding a month to January 31 has no single right answer
kofin [note] timestamp #6: the IANA time zone database changes several times a year
kofin [pass] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
kofin [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
kofin [repair] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
