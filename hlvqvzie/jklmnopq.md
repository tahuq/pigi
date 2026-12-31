# cazaq

cazaq is a TypeScript utility that inspects DNS records for udp outline issues and returns a precise exit code.

cazaq - udp outline for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cazaq sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |

## Motivation

Background. Trailing dots make a name absolute; without one it may be completed with a search domain. On top of that, wildcard records do not match names that exist with other types.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
cazaq [note] record #1: trailing dots make a name absolute; without one it may be co
cazaq [note] record #2: wildcard records do not match names that exist with other ty
cazaq [repair] record #3: TTLs are cached by resolvers, so lowering one takes effect o
cazaq [repair] record #4: TXT records longer than 255 bytes are split into several str
cazaq [pass] record #5: a CNAME cannot coexist with other records at the same name
cazaq [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
cazaq [note] record #7: trailing dots make a name absolute; without one it may be co
cazaq [repair] record #8: wildcard records do not match names that exist with other ty
cazaq [pass] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
