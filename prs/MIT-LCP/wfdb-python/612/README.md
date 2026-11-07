# Fix rr2ann with times and with a symbol column
wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/612 · bug fix · merged · 2026-10-31

## What we did
We fixed two `rr2ann` bugs. First, with `as_time=True`, times were converted to samples by truncation, so 0.29 s at 100 Hz gave sample 28 instead of 29 (`0.29*100` is `28.999999999999996`). Second, the documented symbol column made the array hold strings, and `np.cumsum` then raised a `TypeError`. Intervals are now summed as floats and rounded once, and symbol columns work.

## How we caught it
Self-sourced, no linked issue. We found it by running the function. The PR shows the off-by-one result and the `TypeError` from the docstring's own symbol-column usage.

## Why this fix
Our first version converted intervals to integers before `cumsum`. The maintainer, tompollard, pointed out this truncates each interval, so error accumulates. For `[4.5, 4.5, 4.5]` he showed `main` gives `[4, 9, 13]` and the PR gave `[4, 8, 12]`. String intervals like `"4.5"` also raised `ValueError`. We switched to summing as floats and rounding once, which fixes both and keeps non-symbol behaviour sensible. The final result for that case is `[4, 9, 14]`.

Tests cover times that truncate wrongly, intervals with a symbol column, the docstring example, and the `4.5` case with and without symbols. Two of them fail on `main`, and the `4.5` test fails on the integer-first version. We added a changelog note and rebased.

## Outcome
Merged after the review change. The maintainer approved with "lgtm".
