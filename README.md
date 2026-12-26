# humanfriendly-blood: a port of the Python library humanfriendly in Blood

humanfriendly-blood is an independent port of part of the Python library [humanfriendly](https://github.com/xolox/python-humanfriendly) 10.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: file sizes, lengths and time spans that people can read and type. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/formats.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`format_size`, `parse_size`, `format_timespan`, `parse_timespan`, `format_length`, `parse_length`, `format_number` and `round_number`

**Limits:** Nothing for terminals: no tables, spinners, prompts or colors, and no `parse_date`. Refuses text outside ASCII, numbers that are not `int` or `float`, lengths over 15 digits and time spans over 18 digits. The parsers have shorter error messages.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/humanfriendly-blood.git
cd humanfriendly-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("humanfriendly")
```

## Tests

3 tests in Blood, and 9885 cases with the same result as the original. The port refused 773 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Format 500 sizes | 2.51 | 1.83 | 1.4 times faster |
| Parse 500 sizes | 3.32 | 1.33 | 2.5 times faster |
| Format 500 time spans | 7.03 | 2.37 | 3.0 times faster |
| Format one number | 0.004 | 0.00236 | 1.7 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can humanfriendly-blood replace the Python library humanfriendly?

Only for the part it covers: `format_size`, `parse_size`, `format_timespan`, `parse_timespan`, `format_length`, `parse_length`, `format_number` and `round_number`. Nothing for terminals: no tables, spinners, prompts or colors, and no `parse_date`. Refuses text outside ASCII, numbers that are not `int` or `float`, lengths over 15 digits and time spans over 18 digits. The parsers have shorter error messages. For input it does not cover it stops with an error. You build it yourself, and importing humanfriendly still loads the original.

### Is humanfriendly-blood faster than humanfriendly?

In the main task (Format 500 sizes) this project measured 2.51 ms for the original and 1.83 ms for the Blood version, which is 1.4 times faster. No measured task was slower.

### Does humanfriendly-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
