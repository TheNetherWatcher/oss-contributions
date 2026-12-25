# Fit the physical range in the EDF header fields
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/1031 · bug · merged · opened 2026-12-24

## What we did
wfdb_to_edf cut the physical range off after 8 characters, which removed the exponent of very large or very small values, so the file could not be read or had the wrong scale. Rounds both ends to the same decimal place so they fit, with an exponent when that keeps more digits.

## How we caught it
Found by reading the source and reproducing it; no existing report found.

## Why this fix
Rounding both ends alike avoids shifting the signal. Values that already fitted are unchanged.

## Results
Five of six new cases fail before, all pass after. 2954 offline tests pass.

## Outcome
Merged on 2026-12-24.
