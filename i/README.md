# futip

futip exists because duplicate roster on YAML documents kept going wrong in our scripts.

futip - duplicate roster for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

Background. A document can hold several streams separated by ---. On top of that, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Running it

```sh
npx futip sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
futip [note] document #1: a document can hold several streams separated by ---
futip [pass] document #2: the Norway problem: unquoted NO, off and y become booleans u
futip [pass] document #3: anchors and aliases can expand exponentially (the billion la
futip [repair] document #4: tabs are not allowed for indentation, only spaces
futip [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
futip [pass] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
futip [repair] document #7: a document can hold several streams separated by ---
futip [repair] document #8: the Norway problem: unquoted NO, off and y become booleans u
futip [pass] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
