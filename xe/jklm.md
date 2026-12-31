# meted

I wrote meted after the third time hole baseline in geographic coordinates broke a release; it is one Python file.

meted - hole baseline for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/sudipiku/releases) and [wiki](https://github.com/tahuq/sudipiku/wiki)

## Motivation

Background. GeoJSON puts longitude before latitude, the reverse of most maps. On top of that, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m meted sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.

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
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling.

## Sample output

```
meted [repair] point #1: GeoJSON puts longitude before latitude, the reverse of most 
meted [repair] point #2: WGS84 and web mercator coordinates look alike but are not in
meted [note] point #3: degrees-minutes-seconds strings use several symbol conventio
meted [pass] point #4: ring winding order matters in GeoJSON RFC 7946
meted [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
meted [repair] point #6: polygons that cross the antimeridian need special handling
meted [pass] point #7: GeoJSON puts longitude before latitude, the reverse of most 
meted [note] point #8: WGS84 and web mercator coordinates look alike but are not in
meted [repair] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

meted only handles hole baseline for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
