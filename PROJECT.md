# IS 218 Test 1 Project

**Student:** Ximena Macavilca
**Purpose:** Add and subtract two integers and verify the results with pytest.

## Setup and tests

Create and activate the local environment, install the committed dependencies, and
run pytest:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest
python -m pytest tests checks -v
```

The `.venv` directory is local and ignored because it contains machine-specific
installed packages. `requirements.txt` is committed so another developer or CI can
recreate the same dependency versions.

The first pytest command runs six calculator tests. The second also runs the six supplied acceptance checks.

## Why test a negative result?

In `test_subtract_negative_result`, the assertion `assert subtract(3, 5) == -2` checks that the second number is subtracted from the first. Reversing the numbers would give 2, so this test catches a mistake that a test with equal inputs would miss.

## Issue tracking

- [Issue 1: Set up a reproducible Python project](https://github.com/XimenaMacavilca12/is218_test1_official/issues/1)
- [Issue 2 — Addition](https://github.com/XimenaMacavilca12/is218_test1_official/issues/2)
- [Issue 3 — Subtraction](https://github.com/XimenaMacavilca12/is218_test1_official/issues/3)
- [Issue 4 — Documentation and verification](https://github.com/XimenaMacavilca12/is218_test1_official/issues/4)
