# qidok

qidok exists because tcp catalog on DNS records kept going wrong in our scripts.

qidok - tcp catalog for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

The short version: SPF allows at most 10 DNS lookups during evaluation. Also, TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx qidok sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.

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
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name.

## Sample output

```
qidok [pass] record #1: SPF allows at most 10 DNS lookups during evaluation
qidok [pass] record #2: TXT records longer than 255 bytes are split into several str
qidok [note] record #3: wildcard records do not match names that exist with other ty
qidok [pass] record #4: trailing dots make a name absolute; without one it may be co
qidok [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
qidok [pass] record #6: a CNAME cannot coexist with other records at the same name
qidok [note] record #7: SPF allows at most 10 DNS lookups during evaluation
qidok [pass] record #8: TXT records longer than 255 bytes are split into several str
qidok [repair] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qidok only handles tcp catalog for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
