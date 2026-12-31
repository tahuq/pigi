# vebax

vebax checks version strings for unstable breakdown problems and prints a short, stable report you can diff in CI.

vebax - unstable breakdown for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

Background. Build metadata after + is ignored for precedence. On top of that, leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vebax sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
vebax [note] version #1: build metadata after + is ignored for precedence
vebax [pass] version #2: leading zeros in numeric fields are invalid
vebax [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
vebax [note] version #4: pre-release versions sort before the release with the same c
vebax [pass] version #5: a leading v is common in tags but not part of the semver gra
vebax [repair] version #6: numeric pre-release identifiers compare numerically, others 
vebax [repair] version #7: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vebax only handles unstable breakdown for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
