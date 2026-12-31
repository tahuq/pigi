# dibal

dibal is a TypeScript utility that inspects YAML documents for duplicate ranking issues and returns a precise exit code.

dibal - duplicate ranking for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

The short version: anchors and aliases can expand exponentially (the billion laughs pattern). Also, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx dibal sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
dibal [pass] document #1: anchors and aliases can expand exponentially (the billion la
dibal [repair] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
dibal [repair] document #3: a document can hold several streams separated by ---
dibal [note] document #4: tabs are not allowed for indentation, only spaces
dibal [repair] document #5: the Norway problem: unquoted NO, off and y become booleans u
dibal [repair] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
dibal [note] document #7: anchors and aliases can expand exponentially (the billion la
dibal [note] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
dibal [repair] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
