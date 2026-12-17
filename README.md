# gowic-stash-scan

gowic-stash-scan grew out of a script I kept copying between projects to handle stash scan in Git repositories.

gowic-stash-scan: compact git utility for stash scan (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about stash scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/gowic-stash-scan/releases) and [wiki](https://github.com/fehoz/gowic-stash-scan/wiki)

## Why

The tool exists because branch names can contain slashes, which look like paths. A related trap is that tags can be lightweight or annotated, with different metadata.

## Install

```sh
pip install git+https://github.com/fehoz/gowic-stash-scan
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m gowic-stash-scan input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N refs |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Shallow clones hide history that age checks depend on.
- Default branch names vary between main, master and others.
- Merged branches are not always deleted on the remote.

## FAQ

**What about very large inputs?**
It streams refs where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Branch names can contain slashes, which look like paths. Tags can be lightweight or annotated, with different metadata. Shallow clones hide history that age checks depend on. Default branch names vary between main, master and others. Merged branches are not always deleted on the remote. Commit dates and author dates differ after a rebase.

## Example report

```
gowic-stash-scan: ref 1: fix - branch names can contain slashes, which look like paths
gowic-stash-scan: ref 2: ok - tags can be lightweight or annotated, with different metadat
gowic-stash-scan: ref 3: warn - shallow clones hide history that age checks depend on
gowic-stash-scan: ref 4: warn - default branch names vary between main, master and others
gowic-stash-scan: ref 5: fix - merged branches are not always deleted on the remote
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
