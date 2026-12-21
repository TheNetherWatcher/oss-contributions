# Don't add a trailing newline to folded fields in DCF input

- **Repo:** johnkerl/miller (10076★)
- **PR:** https://github.com/johnkerl/miller/pull/2463
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-21
- **Closed/merged:** -
- **Issue:** johnkerl/miller#2462
- **Diff:** +53 -1 in 9 files
- **Languages:** Go

## What

Folded (multi-line) fields in Debian control input were stored with an extra newline, so `mlr --dcf cat` added a line with one space, and one more on every further pass.

## How

The reader trims exactly one trailing newline, which keeps a final ` .` line.

## Impact

Two new cases in test/cases/io-dcf that fail on main. Unit and regression tests pass.
