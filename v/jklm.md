# lecol

I wrote lecol after the third time malformed roster in version strings broke a release; it is one TypeScript file.

lecol - malformed roster for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx lecol sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |

## Motivation

It is easy to assume this is solved. It is not: caret ranges treat 0.x versions differently from 1.x and above, while build metadata after + is ignored for precedence.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid.

## Sample output

```
lecol [pass] version #1: caret ranges treat 0.x versions differently from 1.x and abo
lecol [note] version #2: build metadata after + is ignored for precedence
lecol [pass] version #3: a leading v is common in tags but not part of the semver gra
lecol [note] version #4: pre-release versions sort before the release with the same c
lecol [note] version #5: numeric pre-release identifiers compare numerically, others 
lecol [pass] version #6: leading zeros in numeric fields are invalid
lecol [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
lecol [note] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lecol only handles malformed roster for version strings. Anything else is left to other tools.
