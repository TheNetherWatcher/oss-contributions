# Fix crash when loading base 60 integers that do not fit

- **Repo:** jpsim/Yams (1279★)
- **PR:** https://github.com/jpsim/Yams/pull/520
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +39 -0 in 3 files
- **Languages:** Swift

## What

Loading a base 60 integer that does not fit in the integer type crashed the process.

## How

Uses overflow-checked arithmetic and handles such values like decimal integers that do not fit.

## Impact

`9223372036854775807:59` loads as a string instead of crashing.
