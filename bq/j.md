# sogad

sogad is a Python utility that inspects URLs for slashes triage issues and returns a precise exit code.

sogad - slashes triage for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m sogad sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
sogad [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sogad [repair] URL #2: query parameter order is not significant to most servers but
sogad [pass] URL #3: internationalized domain names are compared in punycode form
sogad [pass] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
sogad [repair] URL #5: default ports (80, 443) are usually dropped in canonical for
sogad [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
sogad [repair] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sogad [note] URL #8: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

sogad only handles slashes triage for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
