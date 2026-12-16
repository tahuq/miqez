# miqez

Lint-style maker notes checks for image metadata, implemented in Python with zero dependencies.

Maker notes checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/miqez/releases) and [wiki](https://github.com/tahuq/miqez/wiki)

## Quick start

```sh
python -m miqez sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

EXIF date-times have no time zone unless the offset tags are present. That alone justifies a check. Add the fact that resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/tahuq/miqez
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- XMP and IPTC can hold conflicting values for the same field.
- Metadata can leak location and device details when images are shared.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

EXIF date-times have no time zone unless the offset tags are present. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. Metadata can leak location and device details when images are shared. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[WARN] miqez tag=1 EXIF date-times have no time zone unless the offset tags are
[WARN] miqez tag=2 resizing tools often drop metadata silently
[WARN] miqez tag=3 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] miqez tag=4 metadata can leak location and device details when images ar
[OK] miqez tag=5 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] miqez tag=6 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
