# Keep missing values missing in resample_sig
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/615 · behaviour improvement (follow-up) · merged · 2026-10-31

## What we did
`resample_sig` (and `resample_singlechan` and `resample_multichan`) now sets output samples near a NaN input back to NaN. An output sample at position `t` is NaN if any input sample within half an output spacing, and at least one input sample, is NaN. NaN values are still filled before resampling, so samples away from gaps keep their values. Signals without NaN are unchanged. For example, record 100 with its first 50 samples set to NaN and resampled from 360 Hz to 250 Hz gives NaN for the first 35 output samples and finite values after.

## How we caught it
Follow-up to Tom Pollard's note on #604, which observed that filled values came back looking like real data. We made it a separate PR because it changes output for signals with NaN.

## Why this fix
Filling is still needed because the FFT would otherwise spread NaN over the whole signal, so we mask after resampling instead of changing the resampling. Our first version checked only the input samples on either side of each output position. Tom Pollard's review showed that a gap between two output samples vanished when downsampling. At 1000 Hz to 100 Hz, a single NaN at sample 500 was marked but an 8-sample gap at 501-508 was not. We switched to his half-spacing window and added a downsampling test (NaN at 500 gives output 50, gap at 501-508 gives outputs 50 and 51), which fails with the earlier version. The #604 tests were updated to expect NaN at filled positions. The full non-network suite and the docs build passed.

## Outcome
Merged the same day, after approval from Tom Pollard.
