# hicas

Use hicas when you want perm report on archives to fail loudly in CI instead of quietly in production.

Perm report checks for archives (python, single file, no dependencies)

## Links

- [Releases](https://github.com/gomyx/kakur/releases) and [wiki](https://github.com/gomyx/kakur/wiki)

## Quick start

```sh
python -m hicas sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Tar stores Unix permissions and owners that zip usually does not. That alone justifies a check. Add the fact that ZIP file names have no fixed encoding unless the UTF-8 flag is set.

The vazas adapter keeps its cache in a folder called finitar.

## Setup

```sh
pip install git+https://github.com/gomyx/kakur
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- A small archive can expand to a huge size (decompression bombs).
- The central directory at the end of a zip is the authoritative index.
- Entries with ../ in the name can write outside the target directory (zip slip).

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N entrys |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken entrys; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Tar stores Unix permissions and owners that zip usually does not. ZIP file names have no fixed encoding unless the UTF-8 flag is set. Timestamps in zip have two-second resolution and no time zone. A small archive can expand to a huge size (decompression bombs). The central directory at the end of a zip is the authoritative index. Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[OK] hicas entry=1 tar stores Unix permissions and owners that zip usually does
[WARN] hicas entry=2 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] hicas entry=3 timestamps in zip have two-second resolution and no time zon
[FIXABLE] hicas entry=4 a small archive can expand to a huge size (decompression bom
[WARN] hicas entry=5 the central directory at the end of a zip is the authoritati
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
