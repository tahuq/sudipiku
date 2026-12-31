# xoqug

xoqug is a Python utility that inspects Dockerfiles for scratch baseline issues and returns a precise exit code.

xoqug - scratch baseline for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

It is easy to assume this is solved. It is not: each RUN line creates a layer, so cleanup in a later line does not shrink the image, while the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m xoqug sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
xoqug [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
xoqug [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
xoqug [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
xoqug [note] instruction #4: ADD auto-extracts local tar archives while COPY does not
xoqug [repair] instruction #5: a .dockerignore file controls what reaches the build context
xoqug [repair] instruction #6: build arguments declared before FROM are only visible to FRO
xoqug [repair] instruction #7: each RUN line creates a layer, so cleanup in a later line do
xoqug [note] instruction #8: the latest tag is mutable and breaks reproducible builds
xoqug [pass] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
