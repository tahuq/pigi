# fovoc

fovoc checks Dockerfiles for rootfs rating problems and prints a short, stable report you can diff in CI.

fovoc - rootfs rating for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/pigi/releases) and [wiki](https://github.com/tahuq/pigi/wiki)

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m fovoc sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/tahuq/pigi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
fovoc [repair] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
fovoc [pass] instruction #2: a .dockerignore file controls what reaches the build context
fovoc [repair] instruction #3: the latest tag is mutable and breaks reproducible builds
fovoc [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
fovoc [note] instruction #5: build arguments declared before FROM are only visible to FRO
fovoc [repair] instruction #6: ADD auto-extracts local tar archives while COPY does not
fovoc [repair] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
fovoc [note] instruction #8: a .dockerignore file controls what reaches the build context
fovoc [repair] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
