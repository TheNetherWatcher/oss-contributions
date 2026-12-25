# Use less memory to write format 212
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/1036 · performance · merged · opened 2026-12-24

## What we did
Writing format 212 made several int64 copies of the signal. Converts to 16 bit integers and picks the bytes from those.

## How we caught it
Found by reading the source and measuring it; no existing report found.

## Why this fix
Follow-up to #607, which did this for formats 16, 24 and 32.

## Results
Peak extra memory for a 346 MB signal: 756 to 194 MB. Identical bytes on 3,000 random arrays.

## Outcome
Merged on 2026-12-24.
