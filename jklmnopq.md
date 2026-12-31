# pinup

I wrote pinup after the third time notify grade in DNS records broke a release; it is one TypeScript file.

pinup - notify grade for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pinup sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |

## Motivation

Background. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. On top of that, TXT records longer than 255 bytes are split into several strings.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types.

## Sample output

```
pinup [note] record #1: TTLs are cached by resolvers, so lowering one takes effect o
pinup [repair] record #2: TXT records longer than 255 bytes are split into several str
pinup [note] record #3: SPF allows at most 10 DNS lookups during evaluation
pinup [note] record #4: a CNAME cannot coexist with other records at the same name
pinup [repair] record #5: trailing dots make a name absolute; without one it may be co
pinup [repair] record #6: wildcard records do not match names that exist with other ty
pinup [repair] record #7: TTLs are cached by resolvers, so lowering one takes effect o
pinup [pass] record #8: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
