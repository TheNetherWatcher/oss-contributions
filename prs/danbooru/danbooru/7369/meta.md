# Fix #7213: Every API request writes to the API key's row twice

- **Repo:** danbooru/danbooru (2958★)
- **PR:** https://github.com/danbooru/danbooru/pull/7369
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-21
- **Closed/merged:** -
- **Issue:** danbooru/danbooru#7213
- **Diff:** +39 -2 in 2 files
- **Languages:** Ruby

## What

API requests could update the API key's row twice, so parallel scripts sharing one key contended on it.

## How

Everything is saved in one update, and the last used time and IP only once a minute or when the IP changes. Every use is still counted.

## Impact

2 updates become 1 on first use or when the IP changes; repeat requests already wrote once. Related tests pass except two that also fail on master locally. Full suite not run.
