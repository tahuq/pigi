# nawiv

nawiv exists because dataurl layout on URLs kept going wrong in our scripts.

nawiv - dataurl layout for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m nawiv sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
nawiv [repair] URL #1: percent-encoding is case-insensitive in hex digits but many 
nawiv [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
nawiv [repair] URL #3: internationalized domain names are compared in punycode form
nawiv [repair] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nawiv [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
nawiv [note] URL #6: query parameter order is not significant to most servers but
nawiv [note] URL #7: percent-encoding is case-insensitive in hex digits but many 
nawiv [repair] URL #8: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nawiv only handles dataurl layout for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
