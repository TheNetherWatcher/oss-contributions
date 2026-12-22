# Fix ZeroDivisionError in fdr() with correction=2 and no decoys

- **Repo:** levitsky/pyteomics (164★)
- **PR:** https://github.com/levitsky/pyteomics/pull/247
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-21
- **Closed/merged:** 2026-12-19
- **Issue:** levitsky/pyteomics#245
- **Diff:** +7 -1 in 2 files
- **Languages:** Python

## What

fdr(..., correction=2) raised ZeroDivisionError on an all-target input because it computed total / decoy before anything else.

## How

Zero decoys now takes the same +1 shortcut: decoy == 0 or total > 10 * decoy. Regression test added to FDRTest for both formulas.

## Impact

tests/test_auxiliary.py passes locally (128 tests).
