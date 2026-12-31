# kabum

kabum exists because uri inventory on DNS records kept going wrong in our scripts.

kabum - uri inventory for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

It is easy to assume this is solved. It is not: a CNAME cannot coexist with other records at the same name, while wildcard records do not match names that exist with other types.

## Running it

```sh
npx kabum sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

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
| `--limit N` | inspect at most N records |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
kabum [repair] record #1: a CNAME cannot coexist with other records at the same name
kabum [note] record #2: wildcard records do not match names that exist with other ty
kabum [pass] record #3: trailing dots make a name absolute; without one it may be co
kabum [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
kabum [note] record #5: TXT records longer than 255 bytes are split into several str
kabum [repair] record #6: TTLs are cached by resolvers, so lowering one takes effect o
kabum [repair] record #7: a CNAME cannot coexist with other records at the same name
kabum [repair] record #8: wildcard records do not match names that exist with other ty
kabum [repair] record #9: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kabum only handles uri inventory for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
