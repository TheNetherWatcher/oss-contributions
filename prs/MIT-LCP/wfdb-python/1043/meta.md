# Add average_beats to average waveforms around annotations

- **Repo:** MIT-LCP/wfdb-python (869★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/1043
- **Type:** feature
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** #1037
- **Diff:** +411 -0 in 5 files
- **Languages:** Python

## What

The existing sigavg reads files itself, so it could not average beats of a record already in memory, and it padded missing positions with zeros.

## How

Adds average_beats, which takes a loaded record and its annotations and returns the average, times and beat counts for each channel, at each channel's own frequency.

## Impact

Missing samples and positions outside the record are left out. Agrees with sigavg on record 100 to within 0.0002 mV.
