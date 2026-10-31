# Allow None for annotations without notes in wrann

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/614
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +26 -0 in 3 files
- **Languages:** Python

## What

wrann rejected None aux notes though docs say None is allowed.

## How

check_field in annotation.py skips None entries in aux_note; tests and changelog added.
