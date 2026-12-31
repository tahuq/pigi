# hapep

hapep checks URLs for dupekey survey problems and prints a short, stable report you can diff in CI.

hapep - dupekey survey for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hapep sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
hapep [note] URL #1: percent-encoding is case-insensitive in hex digits but many 
hapep [repair] URL #2: query parameter order is not significant to most servers but
hapep [repair] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
hapep [repair] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
hapep [note] URL #5: internationalized domain names are compared in punycode form
hapep [note] URL #6: default ports (80, 443) are usually dropped in canonical for
hapep [note] URL #7: percent-encoding is case-insensitive in hex digits but many 
hapep [pass] URL #8: query parameter order is not significant to most servers but
hapep [repair] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
