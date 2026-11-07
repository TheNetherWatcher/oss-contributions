# Fix resample_sig for signals starting with NaN
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/604 · bug fix · merged · 2026-10-31

## What we did
We fixed `resample_sig` returning only NaN when the input starts with NaN. For example, `[nan, 1, 2, 3, 4, 5]` gave an all-NaN output. Leading NaN values now take the first valid value before resampling. `resample_singlechan` and `resample_multichan` are fixed too. We added a changelog entry.

## How we caught it
No linked issue. Not recorded; from the PR description, this looks like self-sourced code reading and a repro on a signal starting with NaN, with records whose first samples are invalid as the motivating case.

## Why this fix
NaN values are filled with `pd.Series.interpolate()` before resampling, which was added for #249. By default it fills forward only. Trailing NaN values took the last valid value, but leading ones stayed NaN, and the FFT resample spread them over the whole output. Passing `limit_direction="both"` fixes that cause, and inner and trailing NaN values behave as before. Tests: a leading-NaN signal gives the same result as the same signal with those values filled (it fails on `main`), and a second test pins inner and trailing NaN behaviour. The full non-network suite and the docs build passed.

## Outcome
Merged the same day. Tom Pollard confirmed the new test fails on `main`, that all-NaN input behaves as before, and that record 100 with its first 50 samples set to NaN now resamples to finite values. He noted that marking invalid regions as NaN in the output could be a separate change, which became #615.
