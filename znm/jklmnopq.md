# lazed

lazed is a TypeScript utility that inspects DNS records for apex ranking issues and returns a precise exit code.

lazed - apex ranking for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx lazed sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
lazed [pass] record #1: wildcard records do not match names that exist with other ty
lazed [note] record #2: SPF allows at most 10 DNS lookups during evaluation
lazed [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
lazed [repair] record #4: a CNAME cannot coexist with other records at the same name
lazed [repair] record #5: TXT records longer than 255 bytes are split into several str
lazed [note] record #6: trailing dots make a name absolute; without one it may be co
lazed [repair] record #7: wildcard records do not match names that exist with other ty
lazed [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
lazed [note] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

lazed only handles apex ranking for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
