# Look up header field specs in dictionaries
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/1033 · performance · merged · opened 2026-12-24

## What we did
Reading and writing headers looked up each field of each signal in a pandas DataFrame. Builds dictionaries from the same tables once and uses those.

## How we caught it
Found by reading the source and measuring it; no existing report found.

## Why this fix
Leaves the tables as they are and changes only the lookups.

## Results
12 signals: rdheader 1.40 to 0.19 ms, wrsamp 5.81 to 0.97 ms. Same results on all 88 sample headers.

## Outcome
Merged on 2026-12-24.
