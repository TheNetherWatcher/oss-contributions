# Check that QRS indices are increasing in compute_hr
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/603 · bug fix / input validation · merged · 2026-10-31

## What we did
`compute_hr` now raises a `ValueError` when `qrs_inds` is not strictly increasing, and the message names the first offending pair. We updated the docstring, added tests and a changelog entry.

## How we caught it
Issue #602, filed by the maintainer (tompollard). Repeated beats gave a `ZeroDivisionError` for lists or `inf` with a warning for arrays, and out-of-order beats gave a negative heart rate.

## Why this fix
Failing loudly with a clear message is better than a confusing error or a silently wrong rate. Our first version used `np.diff`. In review, tompollard pointed out that `np.diff` wraps for unsigned integer arrays, so `[2, 8, 5]` as `uint32` would slip through. We switched to comparing neighbours directly and added that case as a test. We rebased once onto main after #601 merged. The tests cover repeated, decreasing and repeated-last-beat inputs for lists and arrays.

## Outcome
Merged the same day after the review change. The reviewer said the error message naming the bad pair was helpful.
