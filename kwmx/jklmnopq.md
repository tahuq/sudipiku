# fufeg

fufeg checks version strings for resolve grade problems and prints a short, stable report you can diff in CI.

fufeg - resolve grade for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Getting it

```sh
npm install github:tahuq/sudipiku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fufeg sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |

## Motivation

Background. Leading zeros in numeric fields are invalid. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
fufeg [note] version #1: leading zeros in numeric fields are invalid
fufeg [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
fufeg [note] version #3: a leading v is common in tags but not part of the semver gra
fufeg [note] version #4: numeric pre-release identifiers compare numerically, others 
fufeg [note] version #5: build metadata after + is ignored for precedence
fufeg [note] version #6: pre-release versions sort before the release with the same c
fufeg [repair] version #7: leading zeros in numeric fields are invalid
fufeg [repair] version #8: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fufeg only handles resolve grade for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
