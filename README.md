# pasos

pasos is a small Python tool for zero summary on text strings: it reads input, reports what it finds, and exits with a clear status code.

pasos: compact text utility for zero summary (python)


## Links

- [Releases](https://github.com/tahuq/dexos/releases) and [wiki](https://github.com/tahuq/dexos/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/dexos
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m pasos input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, the longest common subsequence is quadratic in time without pruning. Second, Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- Whitespace includes more than space and tab in Unicode.
- A similarity ratio needs a stated denominator to be comparable.
- Grapheme clusters, not code points, are what users see as characters.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
pasos: string 1: ok - the longest common subsequence is quadratic in time without 
pasos: string 2: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
pasos: string 3: fix - case folding is not the same as lowercasing for some scripts
pasos: string 4: fix - whitespace includes more than space and tab in Unicode
pasos: string 5: fix - a similarity ratio needs a stated denominator to be comparab
pasos: string 6: fix - grapheme clusters, not code points, are what users see as ch
pasos: string 7: warn - the longest common subsequence is quadratic in time without 
pasos: string 8: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
