# Open Dev Toolkit

A collection of small, read-only command-line utilities for inspecting and transforming local development files. Requires Python 3.11 or newer. The toolkit uses Python's standard library and runs directly from a checkout.

## Quick start

Clone this repository and run the commands from its root. On systems where the Python command is `python3` or `py -3`, substitute that command for `python`.

```sh
git clone https://github.com/gohanlee/open-dev-toolkit.git
cd open-dev-toolkit
python -m open_dev_toolkit --help
python -m unittest -v
```

| Command | Use it to | Example |
| --- | --- | --- |
| `json-format` | Pretty-print JSON with a configurable indent of 0–8 spaces | `python -m open_dev_toolkit json-format config.json --indent 4` |
| `csv-to-json` | Convert a CSV header and rows into an array of JSON objects | `python -m open_dev_toolkit csv-to-json records.csv` |
| `sha256` | Print the hexadecimal SHA-256 digest of a file | `python -m open_dev_toolkit sha256 release.zip` |
| `text-stats` | Count logical lines, whitespace-separated words, and Unicode characters | `python -m open_dev_toolkit text-stats notes.txt` |

`json-format`, `csv-to-json`, and `text-stats` read UTF-8 text. Pass `-` as the filename to read from standard input. CSV column names must be unique and nonblank, every nonempty row must match the header width, and cells stay strings. Pass `--delimiter ';'` for semicolon-separated input. Text counts include whitespace and normalize CRLF and CR line endings when reading files.

Commands print to standard output. Redirect output to a separate file when you want to keep the result. Exit codes are 0 for success, 1 for input or processing errors, and 2 for invalid command arguments. For malformed CSV quoting, `csv-to-json` reports the last physical line read on standard error.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to pick a starter issue, run the tests, and open a pull request from your fork.

## License

[MIT](LICENSE)
