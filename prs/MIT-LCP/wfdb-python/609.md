# Read units containing any non-whitespace characters

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/609
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +23 -1 in 3 files
- **Languages:** Python

## What

Header units with chars like '.' (a.u.) were truncated and corrupted parsing.

## How

Changes units regex in header.py to accept any non-whitespace characters; tests added.
