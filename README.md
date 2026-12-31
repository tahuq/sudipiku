# boseg

boseg is a TypeScript utility that inspects measured quantities for grain review issues and returns a precise exit code.

boseg - grain review for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Getting it

```sh
npm install github:tahuq/sudipiku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx boseg sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while dimensionless ratios still need a stated base to compare.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
boseg [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
boseg [repair] quantity #2: dimensionless ratios still need a stated base to compare
boseg [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
boseg [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
boseg [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
boseg [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
boseg [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
boseg [pass] quantity #8: dimensionless ratios still need a stated base to compare
boseg [pass] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
