# Fit the physical range in the EDF header fields

- **Repo:** MIT-LCP/wfdb-python (869★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/1031
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-12-24
- **Closed/merged:** 2026-12-24
- **Issue:** -
- **Diff:** +75 -12 in 3 files
- **Languages:** Python

## What

wfdb_to_edf cut the physical range off after 8 characters, which removed the exponent of very large or very small values, so the file could not be read or had the wrong scale.

## How

Rounds both ends to the same decimal place so they fit, with an exponent when that keeps more digits.

## Impact

Five of six new cases fail before, all pass after. 2954 offline tests pass.
