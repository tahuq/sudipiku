# kafow

kafow exists because knot recap on measured quantities kept going wrong in our scripts.

kafow - knot recap for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx kafow sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:tahuq/sudipiku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
kafow [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
kafow [pass] quantity #2: US customary and imperial gallons differ by about 20 percent
kafow [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
kafow [note] quantity #4: the abbreviation m can mean metre or minute depending on con
kafow [repair] quantity #5: dimensionless ratios still need a stated base to compare
kafow [repair] quantity #6: floating-point rounding makes repeated unit conversion drift
kafow [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
kafow [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
kafow [repair] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

kafow only handles knot recap for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
