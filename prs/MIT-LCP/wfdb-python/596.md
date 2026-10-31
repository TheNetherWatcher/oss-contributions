# Skip already-rejected peaks in XQRS backsearch

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/596
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +40 -1 in 3 files
- **Languages:** Python

## What

XQRS backsearch rescanned the same rejected peaks, quadratic on long no-QRS stretches.

## How

Skips already-rejected peaks in backsearch (qrs.py).

## Impact

Record 100 with gap: 10 min 1.7s->0.4s; 40 min 23.4s->1.3s
