# paqub

paqub checks YAML documents for blockmap rubric problems and prints a short, stable report you can diff in CI.

paqub - blockmap rubric for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

It is easy to assume this is solved. It is not: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, while merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx paqub sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:tahuq/sudipiku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---.

## Sample output

```
paqub [note] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
paqub [note] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
paqub [note] document #3: tabs are not allowed for indentation, only spaces
paqub [note] document #4: the Norway problem: unquoted NO, off and y become booleans u
paqub [repair] document #5: anchors and aliases can expand exponentially (the billion la
paqub [pass] document #6: a document can hold several streams separated by ---
paqub [pass] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
paqub [note] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

paqub only handles blockmap rubric for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
