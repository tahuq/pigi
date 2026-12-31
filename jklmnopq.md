# foduk

foduk checks email addresses and headers for footer metrics problems and prints a short, stable report you can diff in CI.

foduk - footer metrics for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m foduk sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, display names with commas must be quoted.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters.

## Sample output

```
foduk [note] address #1: plus addressing (user+tag) is supported by many providers bu
foduk [repair] address #2: display names with commas must be quoted
foduk [note] address #3: the local part is case-sensitive by spec but almost never in
foduk [repair] address #4: a valid syntax says nothing about whether the mailbox exists
foduk [note] address #5: internationalized addresses need SMTPUTF8 support end to end
foduk [pass] address #6: header lines must be folded under 998 characters
foduk [pass] address #7: plus addressing (user+tag) is supported by many providers bu
foduk [repair] address #8: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
