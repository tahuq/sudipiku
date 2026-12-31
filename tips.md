# koqum

koqum is a TypeScript utility that inspects dates and durations for aware rollup issues and returns a precise exit code.

koqum - aware rollup for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while adding a month to January 31 has no single right answer.

## Running it

```sh
npx koqum sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:tahuq/sudipiku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
koqum [pass] timestamp #1: the IANA time zone database changes several times a year
koqum [repair] timestamp #2: adding a month to January 31 has no single right answer
koqum [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
koqum [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
koqum [note] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
koqum [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
koqum [pass] timestamp #7: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

koqum only handles aware rollup for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
