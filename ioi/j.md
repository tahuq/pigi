# hewet

I wrote hewet after the third time dram breakdown in measured quantities broke a release; it is one TypeScript file.

hewet - dram breakdown for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx hewet sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:tahuq/pigi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
hewet [note] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
hewet [note] quantity #2: dimensionless ratios still need a stated base to compare
hewet [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
hewet [note] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
hewet [note] quantity #5: floating-point rounding makes repeated unit conversion drift
hewet [note] quantity #6: the abbreviation m can mean metre or minute depending on con
hewet [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
hewet [note] quantity #8: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hewet only handles dram breakdown for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
