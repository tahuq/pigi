# sohuc

sohuc is a TypeScript utility that inspects YAML documents for asterisk checkup issues and returns a precise exit code.

sohuc - asterisk checkup for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

It is easy to assume this is solved. It is not: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, while the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Running it

```sh
npx sohuc sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces.

## Sample output

```
sohuc [note] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
sohuc [pass] document #2: the Norway problem: unquoted NO, off and y become booleans u
sohuc [note] document #3: a document can hold several streams separated by ---
sohuc [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
sohuc [repair] document #5: anchors and aliases can expand exponentially (the billion la
sohuc [repair] document #6: tabs are not allowed for indentation, only spaces
sohuc [pass] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
sohuc [pass] document #8: the Norway problem: unquoted NO, off and y become booleans u
sohuc [pass] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sohuc only handles asterisk checkup for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
