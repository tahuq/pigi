# cagot

I wrote cagot after the third time sshfp lineage in DNS records broke a release; it is one TypeScript file.

cagot - sshfp lineage for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Running it

```sh
npx cagot sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: trailing dots make a name absolute; without one it may be completed with a search domain, while SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
cagot [repair] record #1: trailing dots make a name absolute; without one it may be co
cagot [note] record #2: SPF allows at most 10 DNS lookups during evaluation
cagot [note] record #3: TXT records longer than 255 bytes are split into several str
cagot [repair] record #4: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cagot only handles sshfp lineage for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
