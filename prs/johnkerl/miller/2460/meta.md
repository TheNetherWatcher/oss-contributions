# Keep the original text of dates and timestamps in YAML input

- **Repo:** johnkerl/miller (10076★)
- **PR:** https://github.com/johnkerl/miller/pull/2460
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-21
- **Closed/merged:** -
- **Issue:** johnkerl/miller#2459
- **Diff:** +45 -0 in 6 files
- **Languages:** Go

## What

Unquoted dates in YAML input came out as Go time strings (2024-01-05 became 2024-01-05 00:00:00 +0000 UTC), which also broke strptime.

## How

Timestamp nodes are marked as strings before decoding, which covers values, map keys, aliases, and merge keys in one place.

## Impact

New unit test and case io-yaml-io/0009. Unit and regression tests pass.
