# Read remote FLAC files with fewer requests

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/621
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-01
- **Closed/merged:** 2026-11-01
- **Issue:** MIT-LCP/wfdb-python#426
- **Diff:** +43 -1 in 3 files
- **Languages:** Python

## What

Reading remote FLAC files made one HTTP request per 32 kB because soundfile reads 8 kB sequentially.

## How

NetFile doubles the next request size (up to 8 MB) when a read continues where the buffer ends; random reads reset to 32 kB; tests added in test_url.py.

## Impact

Requests for a 9.4 MB record 292 to 20; 5.4 MB FLAC 34.7s to 2.0s on a slow test server
