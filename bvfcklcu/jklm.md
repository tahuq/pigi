# vonep

vonep exists because dataurl rollup on URLs kept going wrong in our scripts.

vonep - dataurl rollup for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

The short version: query parameter order is not significant to most servers but breaks naive caching. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m vonep sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
vonep [pass] URL #1: query parameter order is not significant to most servers but
vonep [pass] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
vonep [repair] URL #3: percent-encoding is case-insensitive in hex digits but many 
vonep [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
vonep [note] URL #5: internationalized domain names are compared in punycode form
vonep [pass] URL #6: default ports (80, 443) are usually dropped in canonical for
vonep [note] URL #7: query parameter order is not significant to most servers but
vonep [note] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
vonep [pass] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vonep only handles dataurl rollup for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
