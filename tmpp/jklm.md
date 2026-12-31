# zuhej

zuhej checks dates and durations for naive tally problems and prints a short, stable report you can diff in CI.

zuhej - naive tally for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Getting it

```sh
npm install github:tahuq/sudipiku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zuhej sample.time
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
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, adding a month to January 31 has no single right answer.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year.

## Sample output

```
zuhej [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
zuhej [note] timestamp #2: adding a month to January 31 has no single right answer
zuhej [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
zuhej [note] timestamp #4: leap seconds exist in UTC but most systems ignore them
zuhej [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
zuhej [note] timestamp #6: the IANA time zone database changes several times a year
zuhej [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
zuhej [pass] timestamp #8: adding a month to January 31 has no single right answer
zuhej [note] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
