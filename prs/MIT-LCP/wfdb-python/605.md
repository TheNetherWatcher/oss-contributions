# Reject aux notes that can't be written in wrann

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/605
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +59 -3 in 3 files
- **Languages:** Python

## What

wrann silently wrapped aux notes over 255 bytes or non-Latin-1 chars, corrupting annotations.

## How

Validates aux notes in annotation.py and rejects those that cannot be written; tests added.
