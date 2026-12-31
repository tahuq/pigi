# woqux

woqux is a TypeScript utility that inspects YAML documents for duplicate hygiene issues and returns a precise exit code.

woqux - duplicate hygiene for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx woqux sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N documents |

## Motivation

The short version: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Also, tabs are not allowed for indentation, only spaces.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
woqux [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
woqux [repair] document #2: tabs are not allowed for indentation, only spaces
woqux [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
woqux [note] document #4: anchors and aliases can expand exponentially (the billion la
woqux [note] document #5: a document can hold several streams separated by ---
woqux [repair] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
woqux [pass] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
woqux [note] document #8: tabs are not allowed for indentation, only spaces
woqux [note] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
