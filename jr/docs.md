# muxak

muxak is a Python utility that inspects Dockerfiles for buildkit glance issues and returns a precise exit code.

muxak - buildkit glance for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m muxak sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, build arguments declared before FROM are only visible to FROM lines.

## What it catches

- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
muxak [note] instruction #1: the latest tag is mutable and breaks reproducible builds
muxak [pass] instruction #2: build arguments declared before FROM are only visible to FRO
muxak [repair] instruction #3: a .dockerignore file controls what reaches the build context
muxak [note] instruction #4: ADD auto-extracts local tar archives while COPY does not
muxak [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
muxak [repair] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
muxak [pass] instruction #7: the latest tag is mutable and breaks reproducible builds
muxak [pass] instruction #8: build arguments declared before FROM are only visible to FRO
muxak [note] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
