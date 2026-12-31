# mobile-permission-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check mobile-permission-check`. This repository is archived.

Audit mobile app permission notes for broad access and missing justification.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `missing-justification` | high | Permission justification missing | State user-facing reason |
| `always-location` | medium | Always location permission requested | Prefer when-in-use if possible |
| `background-enabled` | low | Background behavior enabled | Verify need and disclosure |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/mobile-permission-check.git
cd mobile-permission-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
permission location_always justification missing background true
```

```bash
mobile-permission-check examples/sample.txt
```

```text
# mobile-permission-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `missing-justification` in `line:1`: permission justification missing
  - recommendation: state user-facing reason
- **medium** `always-location` in `line:1`: always location permission requested
  - recommendation: prefer when-in-use if possible
- **low** `background-enabled` in `line:1`: background behavior enabled
  - recommendation: verify need and disclosure
```

A record that passes every check looks like this:

```text
permission location_when_in_use justification nearby stores background false
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/mobile_permission_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
