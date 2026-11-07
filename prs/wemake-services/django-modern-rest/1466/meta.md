# Improve performance of _run_checks and _run_async_checks

- **Repo:** wemake-services/django-modern-rest (1525★)
- **PR:** https://github.com/wemake-services/django-modern-rest/pull/1466
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-13
- **Issue:** wemake-services/django-modern-rest#1454
- **Diff:** +201 -27 in 3 files
- **Languages:** Python

## What

Per-request overhead from calling throttle/auth helpers even when not configured. PR closed without merging.

## How

Moves the 'is this check configured' condition into Endpoint._run_checks/_run_async_checks so unconfigured helpers are skipped (no call/await), passing narrowed values as arguments; adds unit tests for sync and async paths.
