# siwoc

siwoc exists because dodge breakdown on color values kept going wrong in our scripts.

siwoc - dodge breakdown for color values, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Running it

```sh
python -m siwoc sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed colors are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
siwoc [repair] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
siwoc [note] color #2: WCAG contrast uses relative luminance, not perceived lightne
siwoc [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
siwoc [note] color #4: named CSS colors differ slightly from X11 names with the sam
siwoc [pass] color #5: sRGB values are gamma-encoded, so averaging them darkens the
siwoc [repair] color #6: alpha may be written as 0-1 or as a percentage
siwoc [pass] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
siwoc [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
siwoc [note] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
