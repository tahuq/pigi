# lolij

I wrote lolij after the third time minorbump layout in version strings broke a release; it is one TypeScript file.

lolij - minorbump layout for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx lolij sample.semver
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
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
lolij [pass] version #1: caret ranges treat 0.x versions differently from 1.x and abo
lolij [repair] version #2: pre-release versions sort before the release with the same c
lolij [pass] version #3: leading zeros in numeric fields are invalid
lolij [pass] version #4: build metadata after + is ignored for precedence
lolij [pass] version #5: a leading v is common in tags but not part of the semver gra
lolij [note] version #6: numeric pre-release identifiers compare numerically, others 
lolij [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
lolij [pass] version #8: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
