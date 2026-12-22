# Fix ZeroDivisionError in fdr() with correction=2 and no decoys
levitsky/pyteomics · https://github.com/levitsky/pyteomics/pull/247 · bug · merged · opened 2026-11-21

## What we did
fdr(..., correction=2) raised ZeroDivisionError on an all-target input because it computed total / decoy before anything else. Zero decoys now takes the same +1 shortcut: decoy == 0 or total > 10 * decoy. Regression test added to FDRTest for both formulas.

## How we caught it
Self-filed: we found it while reading the code, opened issue #245 with a reproduction, then sent this PR against it.

## Why this fix
The shortcut matches _expectation(0, n) (about 1.0), so the result agrees with qvalues(..., correction=2) on the same input (0.05 for 20 targets).

## Results
tests/test_auxiliary.py passes locally (128 tests).

## Outcome
Merged on 2026-12-19.
