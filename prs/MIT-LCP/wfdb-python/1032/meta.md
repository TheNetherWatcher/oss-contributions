# Skip every unused channel when reading .tff headers

- **Repo:** MIT-LCP/wfdb-python (869★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/1032
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-12-24
- **Closed/merged:** 2026-12-24
- **Issue:** -
- **Diff:** +44 -1 in 3 files
- **Languages:** Python

## What

rdtff stopped at the first unused channel in a .tff header, so later channels had no name and samples could go to the wrong channel.

## How

Skips each unused channel and carries on.

## Impact

Two of three new cases fail before, all pass after. 2951 offline tests pass.
