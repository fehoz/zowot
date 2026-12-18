# zowot

zowot grew out of a script I kept copying between projects to handle line lint in text strings.

zowot: compact text utility for line lint (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about line lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/zowot/releases) and [wiki](https://github.com/fehoz/zowot/wiki)

## Usage

```sh
python -m zowot input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, Unicode normalization (NFC vs NFD) changes byte-level comparisons. Second, whitespace includes more than space and tab in Unicode.

## Install

```sh
pip install git+https://github.com/fehoz/zowot
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- Grapheme clusters, not code points, are what users see as characters.
- A similarity ratio needs a stated denominator to be comparable.
- The longest common subsequence is quadratic in time without pruning.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning.

## Example report

```
zowot: string 1: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
zowot: string 2: ok - whitespace includes more than space and tab in Unicode
zowot: string 3: ok - case folding is not the same as lowercasing for some scripts
zowot: string 4: fix - grapheme clusters, not code points, are what users see as ch
zowot: string 5: fix - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
