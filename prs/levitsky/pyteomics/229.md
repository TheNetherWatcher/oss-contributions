# Speed up coverage_mask with str.find and a difference array

- **Repo:** levitsky/pyteomics (164★)
- **PR:** https://github.com/levitsky/pyteomics/pull/229
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-01
- **Closed/merged:** 2026-11-04
- **Issue:** -
- **Diff:** +22 -5 in 2 files
- **Languages:** Python

## What

coverage_mask used a regex lookahead per peptide, a full scan of the protein each time.

## How

Uses protein.find(peptide, i+1) and a +1/-1 difference array with running sum in parser.py; empty peptides skipped; tests added.

## Impact

2,000 peptides 0.42s to 0.023s; 4,606 peptides 0.98s to 0.054s
