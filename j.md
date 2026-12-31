# palok

palok is a Python utility that inspects color values for primaries outline issues and returns a precise exit code.

palok - primaries outline for color values, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

Background. Alpha may be written as 0-1 or as a percentage. On top of that, hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m palok sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
palok [pass] color #1: alpha may be written as 0-1 or as a percentage
palok [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
palok [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
palok [pass] color #4: named CSS colors differ slightly from X11 names with the sam
palok [note] color #5: WCAG contrast uses relative luminance, not perceived lightne
palok [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
palok [repair] color #7: alpha may be written as 0-1 or as a percentage
palok [note] color #8: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

palok only handles primaries outline for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
