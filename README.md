# py-uboot-env

Read, modify, and write binary U-Boot environment images from Python or the `uboot-env` command line.

[![PyPI version](https://img.shields.io/pypi/v/py-uboot-env.svg)](https://pypi.org/project/py-uboot-env/)
[![License](https://img.shields.io/github/license/cubix-mx/py-uboot-env.svg)](https://github.com/cubix-mx/py-uboot-env/blob/main/LICENSE)

## Installation

Requires Python 3.8 or newer.

```bash
python -m pip install py-uboot-env
```

## Command line

Pass a binary U-Boot environment image as the first argument after the subcommand.

```bash
uboot-env dump u-boot.env
uboot-env get u-boot.env bootdelay
```

`set`, `delete`, and `edit` write back to the input file. Make a copy before editing an image you plan to use on a device.

```bash
cp u-boot.env u-boot-edited.env
uboot-env set u-boot-edited.env bootdelay 5
uboot-env set u-boot-edited.env temporary_var example
uboot-env delete u-boot-edited.env temporary_var
```

`uboot-env edit u-boot-edited.env` opens the variables as `key=value` lines using the `editor` executable on your `PATH`. If your system does not provide that command, use `set` and `delete`.

### Dependency graphs

The `graph` subcommand starts at `bootcmd` and follows recognized variable references, assignments, and `run` commands. It uses static analysis of the environment text. If you have [Graphviz](https://graphviz.org/) installed, use `dot` to render the output.

```bash
uboot-env graph u-boot.env > u-boot.dot
dot -Tsvg u-boot.dot -o u-boot.svg
```

## Python API

### Working with paths

```python
from py_uboot_env import load_env

env = load_env('u-boot.env')
print(env.get('bootdelay', '3'))
env.set('bootdelay', '5')
env.delete('unused_var')
env.save('u-boot-edited.env')
```

### Working with binary file handles

```python
from io import BytesIO

from py_uboot_env import dump_env, load_env

with open('u-boot.env', 'rb') as source:
    env = load_env(source)

env.set('bootdelay', '5')
buffer = BytesIO()
dump_env(env, buffer)
buffer.seek(0)
assert load_env(buffer).get('bootdelay') == '5'
```

Use `format_env(env)` to get the variables as a readable string of `key=value` lines.

## Supported image format

- The package reads standalone binary environment images with a little-endian CRC32 header and ASCII `key=value` entries.
- The size limit is 8 MiB. An image needs at least 6 bytes with a standard four-byte header or 7 bytes with a five-byte header. On save, the package recalculates the CRC, preserves the image size, and raises an error if the variables and terminator would exceed that size.
- The reader recognizes a five-byte header with a redundancy flag. The writer emits `0` for that flag and has no logic for choosing between redundant copies. Use board-specific tooling for writes that must preserve or manage redundancy flags.

## Development

Install the package in editable mode and run the tests from the repository root.

```bash
python -m pip install -e . pytest
python -m pytest
```

GitHub Actions tests pushes on branches and pull requests targeting `main`. The matrix covers Python 3.8 through 3.11 on Linux, macOS, and Windows.

To publish a release, update the version in `pyproject.toml` and `src/py_uboot_env/__init__.py`, then merge the changes to `main`. Push a matching version tag, such as `v1.1.1`, to run the test matrix, build the wheel and source archive, and publish both to PyPI through Trusted Publishing. Create the GitHub Release from that tag to share release notes. PyPI uses this README as the project description and `pyproject.toml` for package metadata at upload time.

## License

This project is dedicated to the public domain under [The Unlicense](https://github.com/cubix-mx/py-uboot-env/blob/main/LICENSE).

## Acknowledgments

- [U-Boot Project](https://www.denx.de/wiki/U-Boot)
- [Original code by Dave Jones](https://gist.github.com/waveform80/62f3cc34dc87b8c26e6febc7f28c404e), the foundation for this package
