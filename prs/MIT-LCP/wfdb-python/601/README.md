# Use the last RR interval in compute_hr
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/601 · bug fix · merged · opened and merged 2026-10-31

## What we did
`compute_hr` looped over `len(qrs_inds) - 2` and then copied the last rate forward, so the interval between the last two beats was never used. We changed the loop to cover every RR interval, and the last one now fills to the end of the signal. We also documented which interval each sample's rate comes from, and added a changelog entry.

## How we caught it
Self-sourced, from reading the code and trying small cases. For example, `compute_hr(14, [0, 2, 6, 12], fs=60)` gave 900 bpm after the last beat instead of 600. `compute_hr(10, [2, 6], fs=1)` returned only NaN even though the `len < 2` guard implies two beats are enough. It's related to issue #185, but that report was mostly caused by non-beat annotations, so the PR doesn't close it.

## Why this fix
The root cause was an off-by-one in the loop bound, plus a "repeat the previous rate" tail. We fixed the bound rather than patching the tail. On record 100 with reference annotations, only the 8 samples after the last beat change. The tests were written to fail on `main`. They are `test_uses_last_rr_interval` and `test_two_beats`. Review by maintainer tompollard also found an `IndexError` when the last beat lies past the end of the signal. We fixed that and added `test_last_beat_past_end`. He also asked for a rebase, since #599 had touched the same changelog spot, and suggested a docstring sentence. We did both, and rebased again after #600 merged.

## Outcome
Approved and merged within about an hour. The maintainer said "Thanks so much for all of these fixes!" It led to a follow-up PR, #603, for an issue he raised about non-increasing `qrs_inds`.
