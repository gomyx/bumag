# macum
Time zones are often implied rather than written.

Two details cause most bugs here.


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ansi strip scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/macum/releases) and [wiki](https://github.com/fehoz/macum/wiki)

## Why

This repository holds macum, a dependency-free Python helper that makes ansi strip scan on log files predictable. Trace IDs may be hex, UUIDs or base64 depending on the tracer. The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation.

## Usage



```sh
python -m macum input.log
```



ANSI colour codes end up in files when a TTY is detected wrongly.



```python
from main import run

status = run(["--report", "data.log"])
print(status)
```



Exit status is 0 when every line passes, 1 when something needs attention, 4 on bad input.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Multi-line stack traces break line-oriented tools.
- Timestamps come in several formats in the same file once services are mixed.

## Install



```sh
pip install git+https://github.com/fehoz/macum
```



No runtime dependencies. Multi-line stack traces break line-oriented tools.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Limitations

Or from code:

## Contributing

Small pull requests with a test case are welcome.

## Background

Second, time zones are often implied rather than written. Log rotation can split one event across two files. Add a fixture and an expected report for every bug you fix. Defaults are strict; flags relax them. Timestamps come in several formats in the same file once services are mixed. The parser never guesses silently; it reports ambiguity.

## Example report



```
macum: line 1: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
macum: line 2: fix - time zones are often implied rather than written
macum: line 3: warn - ANSI colour codes end up in files when a TTY is detected wro
macum: line 4: ok - multi-line stack traces break line-oriented tools
macum: line 5: ok - timestamps come in several formats in the same file once ser
macum: line 6: fix - log rotation can split one event across two files
macum: line 7: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
```



## Testing

It does not try to repair every malformed line; it reports what it cannot handle. Errors go to stderr and findings to stdout.

## Design choices

Tested with Python 3.10+. First, trace IDs may be hex, UUIDs or base64 depending on the tracer. macum: compact log utility for ansi strip scan (python)

## Changelog

- 0.1.0: first release.
