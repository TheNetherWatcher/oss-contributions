# Use less memory to write format 212

- **Repo:** MIT-LCP/wfdb-python (869★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/1036
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-24
- **Closed/merged:** 2026-12-24
- **Issue:** -
- **Diff:** +16 -16 in 2 files
- **Languages:** Python

## What

Writing format 212 made several int64 copies of the signal.

## How

Converts to 16 bit integers and picks the bytes from those.

## Impact

Peak extra memory for a 346 MB signal: 756 to 194 MB. Identical bytes on 3,000 random arrays.
