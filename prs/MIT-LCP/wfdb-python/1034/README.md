# Vectorize the averaging loop in sigavg
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/1034 · performance · merged · opened 2026-12-24

## What we did
sigavg added up beats one sample at a time in Python. Adds up all beats at once for each window position.

## How we caught it
Found by reading the source and measuring it; no existing report found.

## Why this fix
Going by window position keeps memory low for long windows.

## Results
36,000 beats: 0.82 s to 0.059 s; 12 signals with a wide window: 2.17 s to 0.031 s. Identical results.

## Outcome
Merged on 2026-12-24.
