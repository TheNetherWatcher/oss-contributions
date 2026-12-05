# Respect fixed intercept b in linear_regression when a is not given

- **Repo:** levitsky/pyteomics (164★)
- **PR:** https://github.com/levitsky/pyteomics/pull/248
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-21
- **Closed/merged:** 2026-12-03
- **Issue:** levitsky/pyteomics#246
- **Diff:** +8 -0 in 2 files
- **Languages:** Python

## What

linear_regression_vertical (and the linear_regression alias) silently overwrote a fixed intercept b when slope a was not given, because that case fell through to np.polyfit.

## How

Adds the missing branch: with the intercept held at b, the least-squares slope is sum((y - b) * x) / sum(x ** 2); r and stderr are computed as in the other branches. Regression test added to RegressionTest.

## Impact

linear_regression([1, 2, 3, 4], [3, 5, 7, 9.5], b=0.0) went from a=2.15, b=0.75 to a=2.4, b=0.0. tests/test_auxiliary.py passes locally (128 tests).
