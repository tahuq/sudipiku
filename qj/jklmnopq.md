# xajoh

I wrote xajoh after the third time image findings in Dockerfiles broke a release; it is one Python file.

xajoh - image findings for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m xajoh sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context.

## Sample output

```
xajoh [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
xajoh [repair] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
xajoh [repair] instruction #3: build arguments declared before FROM are only visible to FRO
xajoh [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
xajoh [note] instruction #5: each RUN line creates a layer, so cleanup in a later line do
xajoh [note] instruction #6: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xajoh only handles image findings for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
