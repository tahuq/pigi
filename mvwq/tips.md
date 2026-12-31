# godes

godes checks Dockerfiles for readonly hotspot problems and prints a short, stable report you can diff in CI.

godes - readonly hotspot for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

It is easy to assume this is solved. It is not: ADD auto-extracts local tar archives while COPY does not, while build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m godes sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
godes [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
godes [repair] instruction #2: build arguments declared before FROM are only visible to FRO
godes [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
godes [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
godes [pass] instruction #5: a .dockerignore file controls what reaches the build context
godes [note] instruction #6: the latest tag is mutable and breaks reproducible builds
godes [note] instruction #7: ADD auto-extracts local tar archives while COPY does not
godes [pass] instruction #8: build arguments declared before FROM are only visible to FRO
godes [note] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
