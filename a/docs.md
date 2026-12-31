# wohas

I wrote wohas after the third time folded checkup in YAML documents broke a release; it is one TypeScript file.

wohas - folded checkup for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx wohas sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:tahuq/sudipiku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---.

## Sample output

```
wohas [note] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
wohas [repair] document #2: anchors and aliases can expand exponentially (the billion la
wohas [pass] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
wohas [note] document #4: tabs are not allowed for indentation, only spaces
wohas [note] document #5: the Norway problem: unquoted NO, off and y become booleans u
wohas [pass] document #6: a document can hold several streams separated by ---
wohas [repair] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
wohas [repair] document #8: anchors and aliases can expand exponentially (the billion la
wohas [repair] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wohas only handles folded checkup for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
