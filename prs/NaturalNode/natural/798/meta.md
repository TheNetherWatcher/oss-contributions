# Speed up LevenshteinDistance and spellcheck corrections

- **Repo:** NaturalNode/natural (10882★)
- **PR:** https://github.com/NaturalNode/natural/pull/798
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-04
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +112 -4 in 4 files
- **Languages:** JavaScript, TypeScript

## What

LevenshteinDistance and Spellcheck.getCorrections spent most time on allocation and quadratic dedup bookkeeping.

## How

Plain Levenshtein path uses two numeric rows instead of a full object matrix; spellcheck edits() dedups with a Set and uses push instead of concat; search/Damerau paths unchanged; outputs identical.

## Impact

Levenshtein 6 chars 6.0x, 20 chars 13.5x, 100 chars 17.0x, 500 chars 30.1x; getCorrections distance 1 2.4x, distance 2 4.9x
