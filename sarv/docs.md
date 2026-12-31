# tazuf

tazuf checks measured quantities for mega rollup problems and prints a short, stable report you can diff in CI.

tazuf - mega rollup for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx tazuf sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:tahuq/sudipiku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
tazuf [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
tazuf [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
tazuf [repair] quantity #3: dimensionless ratios still need a stated base to compare
tazuf [note] quantity #4: floating-point rounding makes repeated unit conversion drift
tazuf [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
tazuf [pass] quantity #6: the abbreviation m can mean metre or minute depending on con
tazuf [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
tazuf [note] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

tazuf only handles mega rollup for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
