# lehob

lehob checks log files for burst guard problems and prints a short, stable report you can diff in CI.

lehob: compact log utility for burst guard (python)


## Links

- [Releases](https://github.com/fehoz/lehob/releases) and [wiki](https://github.com/fehoz/lehob/wiki)

## Why

The tool exists because trace IDs may be hex, UUIDs or base64 depending on the tracer. A related trap is that ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/lehob
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lehob input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written.

## Example report

```
lehob: line 1: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
lehob: line 2: ok - ANSI colour codes end up in files when a TTY is detected wro
lehob: line 3: warn - multi-line stack traces break line-oriented tools
lehob: line 4: ok - log rotation can split one event across two files
lehob: line 5: fix - timestamps come in several formats in the same file once ser
lehob: line 6: warn - time zones are often implied rather than written
lehob: line 7: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
lehob: line 8: fix - ANSI colour codes end up in files when a TTY is detected wro
lehob: line 9: fix - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
