# Use NumPy for the digital range check in check_sig_cohesion
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/610 · performance · merged · 2026-10-31

## What we did
`check_sig_cohesion` now uses `np.min` and `np.max` for the per-channel digital range check, in both the single-frequency and expanded paths. Before, it used Python's built-in `min` and `max`. For a 4-hour, 8-channel 500 Hz record in format 16, the check went from 2.41 s to 0.07 s and `wrsamp` from 2.85 s to 0.45 s. Format 212 showed a similar gain. Written files are unchanged.

## How we caught it
Self-sourced profiling of `wrsamp` on large records. The check took about 85% of `wrsamp` time. No linked issue.

## Why this fix
The built-ins iterate a NumPy array one element at a time, so replacing them with the vectorised calls fixes the cause and keeps the comparison logic as is. There were no tests for this check, so we added `TestSigCohesion`. It rejects a value just outside the range in the last sample, in both paths, and allows the smallest and largest values of each format. These tests pass on `main` too and fail if the check skips the last sample. The PR notes related PR #607, which speeds up byte packing in the same call and touches only the changelog and test file in common. The full non-network suite and the docs build passed.

## Outcome
Merged. Tom Pollard welcomed the new tests and measured a 1-hour, 8-channel record going from 0.61 s to 0.02 s on his machine.
