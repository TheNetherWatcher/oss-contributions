# Fix correct_peaks for peaks near the start of the signal

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/613
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +35 -2 in 3 files
- **Languages:** Python

## What

correct_peaks moved peaks near the signal start to wrong positions, often negative indices.

## How

Flips the sign of the 'adjust early values' correction in peaks.py; tests and changelog added.
