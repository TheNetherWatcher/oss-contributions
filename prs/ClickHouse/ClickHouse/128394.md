# Make the regexp analyzer's POSIX named class lookup linear

- **Repo:** ClickHouse/ClickHouse (50796★)
- **PR:** https://github.com/ClickHouse/ClickHouse/pull/128394
- **Type:** performance
- **Status:** open
- **Opened:** 2026-10-31
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +38 -6 in 3 files
- **Languages:** C++, SQL

## What

Regexp analyzer POSIX class lookup was quadratic for many '[:' with no ':]'.

## How

Finds last ':]' once with rfind and passes it to skipPosixNamedClass so later '[:' return immediately; OptimizedRegularExpression.cpp plus stateless test.

## Impact

250,000 '[:': 28.9 s -> <0.001 s
