# baqan

baqan is a Python utility that inspects Dockerfiles for stdin recap issues and returns a precise exit code.

baqan - stdin recap for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Running it

```sh
python -m baqan sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: the latest tag is mutable and breaks reproducible builds, while a .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
baqan [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
baqan [pass] instruction #2: a .dockerignore file controls what reaches the build context
baqan [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
baqan [repair] instruction #4: build arguments declared before FROM are only visible to FRO
baqan [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
baqan [pass] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
baqan [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
baqan [note] instruction #8: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
