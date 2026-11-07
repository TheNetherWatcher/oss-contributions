# Match each test annotation at most once in compare_annotations

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/606
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +38 -5 in 3 files
- **Languages:** Python

## What

compare_annotations could match one test annotation to two reference annotations, giving wrong fp/positive predictivity.

## How

Tracks the last matched test annotation in compare() in evaluate.py so it is not reused; test and changelog added.
