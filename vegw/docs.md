# zixax

zixax exists because initial checkup on version strings kept going wrong in our scripts.

zixax - initial checkup for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, leading zeros in numeric fields are invalid.

## Running it

```sh
npx zixax sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:tahuq/sudipiku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence.

## Sample output

```
zixax [note] version #1: numeric pre-release identifiers compare numerically, others 
zixax [pass] version #2: leading zeros in numeric fields are invalid
zixax [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
zixax [repair] version #4: pre-release versions sort before the release with the same c
zixax [repair] version #5: a leading v is common in tags but not part of the semver gra
zixax [pass] version #6: build metadata after + is ignored for precedence
zixax [pass] version #7: numeric pre-release identifiers compare numerically, others 
zixax [note] version #8: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zixax only handles initial checkup for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

zixax only handles initial checkup for version strings. Anything else is left to other tools.
