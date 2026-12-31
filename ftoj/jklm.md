# kameb

kameb exists because leadzero checkup on TOML files kept going wrong in our scripts.

kameb - leadzero checkup for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

It is easy to assume this is solved. It is not: dotted keys and table headers can define the same table in conflicting ways, while arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m kameb sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
kameb [repair] table #1: dotted keys and table headers can define the same table in c
kameb [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
kameb [repair] table #3: local date-times carry no offset and are easy to misread as 
kameb [note] table #4: a table cannot be defined twice, even with the same keys
kameb [repair] table #5: integers are 64-bit, so larger values must be strings
kameb [note] table #6: inline tables cannot span multiple lines in TOML 1.0
kameb [pass] table #7: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

kameb only handles leadzero checkup for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

kameb only handles leadzero checkup for TOML files. Anything else is left to other tools.
