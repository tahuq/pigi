# zalux

zalux checks Dockerfiles for depends layout problems and prints a short, stable report you can diff in CI.

zalux - depends layout for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

It is easy to assume this is solved. It is not: the latest tag is mutable and breaks reproducible builds, while a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m zalux sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
zalux [note] instruction #1: the latest tag is mutable and breaks reproducible builds
zalux [pass] instruction #2: a .dockerignore file controls what reaches the build context
zalux [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
zalux [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
zalux [note] instruction #5: build arguments declared before FROM are only visible to FRO
zalux [note] instruction #6: each RUN line creates a layer, so cleanup in a later line do
zalux [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
zalux [note] instruction #8: a .dockerignore file controls what reaches the build context
zalux [pass] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zalux only handles depends layout for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
