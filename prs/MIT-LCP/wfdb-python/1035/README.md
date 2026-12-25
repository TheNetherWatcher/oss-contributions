# Vectorize the search for flat peaks in find_peaks
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/1035 · performance · merged · opened 2026-12-24

## What we did
find_peaks paired the sides of flat peaks in a Python loop. Pairs neighbouring slope changes with NumPy.

## How we caught it
Found by reading the source and measuring it; no existing report found.

## Why this fix
Replaces only the slow search, so NaN and unsigned inputs behave as before.

## Results
8 h signal: 1.29 s to 0.055 s. Same peaks on 60,000 random inputs.

## Outcome
Merged on 2026-12-24.
