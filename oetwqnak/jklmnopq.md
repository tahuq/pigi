# timob

timob checks TOML files for localdate inventory problems and prints a short, stable report you can diff in CI.

timob - localdate inventory for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

The short version: inline tables cannot span multiple lines in TOML 1.0. Also, local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m timob sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings.

## Sample output

```
timob [note] table #1: inline tables cannot span multiple lines in TOML 1.0
timob [repair] table #2: local date-times carry no offset and are easy to misread as 
timob [repair] table #3: dotted keys and table headers can define the same table in c
timob [note] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
timob [pass] table #5: a table cannot be defined twice, even with the same keys
timob [repair] table #6: integers are 64-bit, so larger values must be strings
timob [note] table #7: inline tables cannot span multiple lines in TOML 1.0
timob [repair] table #8: local date-times carry no offset and are easy to misread as 
timob [pass] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

timob only handles localdate inventory for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
