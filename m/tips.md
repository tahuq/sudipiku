# jojed

I wrote jojed after the third time segment rating in URLs broke a release; it is one Python file.

jojed - segment rating for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jojed sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. On top of that, internationalized domain names are compared in punycode form.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
jojed [note] URL #1: percent-encoding is case-insensitive in hex digits but many 
jojed [note] URL #2: internationalized domain names are compared in punycode form
jojed [note] URL #3: default ports (80, 443) are usually dropped in canonical for
jojed [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
jojed [repair] URL #5: query parameter order is not significant to most servers but
jojed [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
jojed [repair] URL #7: percent-encoding is case-insensitive in hex digits but many 
jojed [note] URL #8: internationalized domain names are compared in punycode form
jojed [note] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
