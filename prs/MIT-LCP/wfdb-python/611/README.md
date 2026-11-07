# Include the right edge of the search window in correct_peaks
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/611 · bug fix (off-by-one) · merged · 2026-10-31

## What we did
`shift_peaks` sliced `sig[ind - r : min(ind + r, sig_len - 1)]`, which left out `ind + r` and the last sample of the signal. We changed the upper bound to `min(ind + r + 1, sig_len)`, so `correct_peaks` searches the full documented radius.

## How we caught it
Not tied to an issue (self-sourced, from reading the code). The PR gives two repros where the true peak sat exactly at `ind + r` or on the last sample and the function returned the wrong index. It says this is the same kind of off-by-one as #572 and #573, which are in a different function.

## Why this fix
It is a one-line change at the root cause, in the slice bound. We checked the effect on record 100 (XQRS and GQRS beats, three radii, four `peak_dir` options). With the radius used in the existing test, only one peak moves. With radius 10 on GQRS beats, almost every peak moves one sample right, and in all 2271 cases the new sample is higher in the smoothed signal, so the old window was cutting off the maximum. Existing test expectations are unchanged, and XQRS and GQRS themselves don't call `correct_peaks`. A new test fails on `main`.

## Outcome
Merged 2026-10-31. While reviewing, the maintainer found a separate sign bug in the "adjust early values" loop, where an offset is subtracted instead of added. We opened #613 for it.
