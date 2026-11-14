# Speed up decoding of annotation files in rdann

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/627
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-07
- **Closed/merged:** 2026-11-08
- **Issue:** -
- **Diff:** +58 -28 in 3 files
- **Languages:** Python,reStructuredText

## What

rdann's decoder looped over the annotation byte array one numpy scalar at a time and built aux notes character by character with chr joins.

## How

Convert the bytes to a plain Python list once (.tolist()) and use int arithmetic in proc_ann_bytes and helpers; decode aux notes with bytes(...).decode('latin-1'). Towncrier changelog entry added. Also removes the numpy-2 OverflowError class from #493/#522.

## Impact

rdann end-to-end 1.8-2.6x (100.atr 4.1 -> 2.0 ms, 12726.wabp 16.5 -> 6.4 ms); identical fields on all sample annotation files.
