# kurap

kurap exists because acre survey on measured quantities kept going wrong in our scripts.

kurap - acre survey for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx kurap sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:tahuq/sudipiku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
kurap [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
kurap [pass] quantity #2: dimensionless ratios still need a stated base to compare
kurap [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
kurap [pass] quantity #4: floating-point rounding makes repeated unit conversion drift
kurap [note] quantity #5: the abbreviation m can mean metre or minute depending on con
kurap [pass] quantity #6: US customary and imperial gallons differ by about 20 percent
kurap [note] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
kurap [pass] quantity #8: dimensionless ratios still need a stated base to compare
kurap [repair] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

kurap only handles acre survey for measured quantities. Anything else is left to other tools.
