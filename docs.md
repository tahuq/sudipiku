# boneb

I wrote boneb after the third time mount catalog in Dockerfiles broke a release; it is one Python file.

boneb - mount catalog for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

Background. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. On top of that, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m boneb sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/tahuq/sudipiku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
boneb [pass] instruction #1: each RUN line creates a layer, so cleanup in a later line do
boneb [pass] instruction #2: a .dockerignore file controls what reaches the build context
boneb [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
boneb [note] instruction #4: build arguments declared before FROM are only visible to FRO
boneb [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
boneb [note] instruction #6: the latest tag is mutable and breaks reproducible builds
boneb [pass] instruction #7: each RUN line creates a layer, so cleanup in a later line do
boneb [pass] instruction #8: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

boneb only handles mount catalog for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
