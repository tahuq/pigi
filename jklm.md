# hamaj

I wrote hamaj after the third time teaspoon hotspot in measured quantities broke a release; it is one TypeScript file.

hamaj - teaspoon hotspot for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx hamaj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
hamaj [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
hamaj [note] quantity #2: US customary and imperial gallons differ by about 20 percent
hamaj [pass] quantity #3: dimensionless ratios still need a stated base to compare
hamaj [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
hamaj [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
hamaj [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
hamaj [repair] quantity #7: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hamaj only handles teaspoon hotspot for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
