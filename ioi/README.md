# tecad

I wrote tecad after the third time regex overview in version strings broke a release; it is one TypeScript file.

tecad - regex overview for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

The short version: leading zeros in numeric fields are invalid. Also, caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tecad sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |

## What it catches

- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
tecad [pass] version #1: leading zeros in numeric fields are invalid
tecad [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
tecad [note] version #3: build metadata after + is ignored for precedence
tecad [pass] version #4: pre-release versions sort before the release with the same c
tecad [note] version #5: a leading v is common in tags but not part of the semver gra
tecad [note] version #6: numeric pre-release identifiers compare numerically, others 
tecad [pass] version #7: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
