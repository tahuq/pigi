# huqus

huqus checks geographic coordinates for pole catalog problems and prints a short, stable report you can diff in CI.

huqus - pole catalog for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

It is easy to assume this is solved. It is not: ring winding order matters in GeoJSON RFC 7946, while WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m huqus sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
huqus [note] point #1: ring winding order matters in GeoJSON RFC 7946
huqus [repair] point #2: WGS84 and web mercator coordinates look alike but are not in
huqus [pass] point #3: polygons that cross the antimeridian need special handling
huqus [pass] point #4: GeoJSON puts longitude before latitude, the reverse of most 
huqus [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
huqus [pass] point #6: degrees-minutes-seconds strings use several symbol conventio
huqus [note] point #7: ring winding order matters in GeoJSON RFC 7946
huqus [repair] point #8: WGS84 and web mercator coordinates look alike but are not in
huqus [note] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

huqus only handles pole catalog for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
