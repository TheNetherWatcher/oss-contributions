# Fix number_format separator placement for negative numbers

- **Repo:** dgilland/pydash (1450★)
- **PR:** https://github.com/dgilland/pydash/pull/292
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-17
- **Issue:** dgilland/pydash#289
- **Diff:** +16 -1 in 4 files
- **Languages:** Python

## What

number_format(-999) returned '-,999' since the minus sign was grouped with digits.

## How

Strips the sign before grouping and reattaches it in strings.py; adds negative-number tests (4 failed before).
