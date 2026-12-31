# zekof

I wrote zekof after the third time defport verdict in URLs broke a release; it is one Python file.

zekof - defport verdict for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

It is easy to assume this is solved. It is not: percent-encoding is case-insensitive in hex digits but many tools compare bytes, while a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m zekof sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
zekof [repair] URL #1: percent-encoding is case-insensitive in hex digits but many 
zekof [pass] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
zekof [repair] URL #3: internationalized domain names are compared in punycode form
zekof [repair] URL #4: query parameter order is not significant to most servers but
zekof [repair] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zekof [repair] URL #6: default ports (80, 443) are usually dropped in canonical for
zekof [pass] URL #7: percent-encoding is case-insensitive in hex digits but many 
zekof [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
zekof [repair] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

zekof only handles defport verdict for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
