# Skip every unused channel when reading .tff headers
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/1032 · bug · merged · opened 2026-12-24

## What we did
rdtff stopped at the first unused channel in a .tff header, so later channels had no name and samples could go to the wrong channel. Skips each unused channel and carries on.

## How we caught it
Found by reading the source and reproducing it; no existing report found.

## Why this fix
One-word fix. The tests build small files, as no real sample with unused channels was available.

## Results
Two of three new cases fail before, all pass after. 2951 offline tests pass.

## Outcome
Merged on 2026-12-24.
