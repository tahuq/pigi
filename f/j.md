# mifan

mifan exists because overwrite leak on TOML files kept going wrong in our scripts.

mifan - overwrite leak for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m mifan sample.toml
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
- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
mifan [pass] table #1: a table cannot be defined twice, even with the same keys
mifan [repair] table #2: integers are 64-bit, so larger values must be strings
mifan [repair] table #3: dotted keys and table headers can define the same table in c
mifan [note] table #4: local date-times carry no offset and are easy to misread as 
mifan [note] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
mifan [pass] table #6: inline tables cannot span multiple lines in TOML 1.0
mifan [note] table #7: a table cannot be defined twice, even with the same keys
mifan [pass] table #8: integers are 64-bit, so larger values must be strings
mifan [pass] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

mifan only handles overwrite leak for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
