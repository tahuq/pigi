# cozov

I wrote cozov after the third time segment recap in URLs broke a release; it is one Python file.

cozov - segment recap for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cozov sample.url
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
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. A path of /a/../b normalizes to /b, which some proxies skip. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form.

## Sample output

```
cozov [pass] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
cozov [repair] URL #2: query parameter order is not significant to most servers but
cozov [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
cozov [repair] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
cozov [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
cozov [note] URL #6: internationalized domain names are compared in punycode form
cozov [note] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
