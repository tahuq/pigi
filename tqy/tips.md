# lepoh

lepoh exists because spoof leak on email addresses and headers kept going wrong in our scripts.

lepoh - spoof leak for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m lepoh sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted.

## Sample output

```
lepoh [pass] address #1: header lines must be folded under 998 characters
lepoh [note] address #2: internationalized addresses need SMTPUTF8 support end to end
lepoh [repair] address #3: plus addressing (user+tag) is supported by many providers bu
lepoh [note] address #4: a valid syntax says nothing about whether the mailbox exists
lepoh [note] address #5: the local part is case-sensitive by spec but almost never in
lepoh [note] address #6: display names with commas must be quoted
lepoh [pass] address #7: header lines must be folded under 998 characters
lepoh [note] address #8: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

lepoh only handles spoof leak for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
