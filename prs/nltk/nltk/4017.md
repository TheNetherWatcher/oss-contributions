# Speed up edit_distance with bit-parallel Levenshtein

- **Repo:** nltk/nltk (14767★)
- **PR:** https://github.com/nltk/nltk/pull/4017
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-04
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +117 -0 in 3 files
- **Languages:** Python

## What

edit_distance filled a full DP table in pure Python.

## How

Myers/Hyyro bit-parallel Levenshtein on Python ints for default settings; falls back to DP otherwise.

## Impact

7.6x (8 chars) to 263x (1000 chars); 38x on WER-style sentence pairs
