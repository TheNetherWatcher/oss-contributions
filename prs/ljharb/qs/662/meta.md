# [Perf] `utils`: `encode`: copy the leading run of unreserved characters as-is

- **Repo:** ljharb/qs (8955★)
- **PR:** https://github.com/ljharb/qs/pull/662
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-05
- **Closed/merged:** 2026-12-08
- **Issue:** https://github.com/ljharb/qs/issues/648
- **Diff:** +100 -3 in 2 files
- **Languages:** JavaScript

## What

utils.encode walked every character even for plain ASCII values that need no escaping.

## How

Copy the leading [A-Za-z0-9_.-] run as-is (char loop up to 32 chars, regex beyond), early return when it is the whole string; rest goes through the existing loop.

## Impact

~1.10x geomean on the repo's stringify suite (both run orders + A/A shown), larger on long values.
