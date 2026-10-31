# Make Nexus CharBuffer tokenizing linear instead of quadratic

- **Repo:** biopython/biopython (5267★)
- **PR:** https://github.com/biopython/biopython/pull/5397
- **Type:** performance
- **Status:** open
- **Opened:** 2026-10-31
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +74 -22 in 3 files
- **Languages:** Python

## What

Nexus CharBuffer tokenizing was quadratic, slow on large charsets/taxsets and TRANSLATE blocks.

## How

CharBuffer keeps the text and an integer read position instead of a list with pop(0) and re-joins; NEWS and TestCharBuffer tests added.

## Impact

16,000-entry charset 1.89s to 0.018s; TRANSLATE 4.42s to 0.041s
