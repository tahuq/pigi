# xekak

xekak exists because wss survey on URLs kept going wrong in our scripts.

xekak - wss survey for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

It is easy to assume this is solved. It is not: query parameter order is not significant to most servers but breaks naive caching, while default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m xekak sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
xekak [pass] URL #1: query parameter order is not significant to most servers but
xekak [note] URL #2: default ports (80, 443) are usually dropped in canonical for
xekak [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
xekak [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
xekak [pass] URL #5: internationalized domain names are compared in punycode form
xekak [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
xekak [pass] URL #7: query parameter order is not significant to most servers but
xekak [pass] URL #8: default ports (80, 443) are usually dropped in canonical for
xekak [pass] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xekak only handles wss survey for URLs. Anything else is left to other tools.
