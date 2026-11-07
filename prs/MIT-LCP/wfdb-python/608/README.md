# Keep invalid samples invalid in smooth_frames
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/608 · bug fix · merged · opened 2026-10-31, merged 2026-10-31

## What we did
When a signal has several samples per frame, `smooth_frames` averages each frame. An invalid sample (for example -32768 in fmt 16) was averaged in with the others and produced a large, valid-looking value. Now any frame containing an invalid sample is set to the channel's invalid value, which becomes NaN in physical units. Valid frames are unchanged. We added a regression test and a changelog entry.

## How we caught it
Self-sourced, no linked issue. The PR body has a minimal repro: a hand-built fmt 16 record with two samples per frame, whose last frame came back as -81.67 instead of NaN. Not recorded how we first spotted it; from the PR it looks like code reading plus comparison with the WFDB C library.

## Why this fix
The WFDB C library (`meansamp()` in `lib/signal.c`) returns an invalid value for any frame with an invalid sample, so we match that reference behaviour. Physical-unit smoothing already gave NaN because NaN propagates through the sum, so only the digital path needed the fix. We left the rounding of valid frames alone because that is a separate issue (#335). The test fails on `main`; `pytest -m "not network"` and the docs build pass.

## Outcome
Merged within hours. The maintainer (tompollard) checked it against `rdsamp` on the sample-data records: on `wave_4`, 3659 invalid frames now match the C output (7 on `main`), and `041s02` matches too. Other multi-frequency records read as before.
