# Respect fixed intercept b in linear_regression when a is not given
levitsky/pyteomics · https://github.com/levitsky/pyteomics/pull/248 · bug · open · opened 2026-11-21

## What we did
linear_regression_vertical (and the linear_regression alias) silently overwrote a fixed intercept b when slope a was not given, because that case fell through to np.polyfit. Adds the missing branch: with the intercept held at b, the least-squares slope is sum((y - b) * x) / sum(x ** 2); r and stderr are computed as in the other branches. Regression test added to RegressionTest.

## How we caught it
Self-filed: we found it while reading the code, opened issue #246 with a reproduction, then sent this PR against it.

## Why this fix
The fixed-a and both-fixed branches already existed; this completes the set with the same r/stderr handling.

## Results
linear_regression([1, 2, 3, 4], [3, 5, 7, 9.5], b=0.0) went from a=2.15, b=0.75 to a=2.4, b=0.0. tests/test_auxiliary.py passes locally (128 tests).

## Outcome
Open, awaiting review.
