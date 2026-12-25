# Do not use the fallback when a repeated option was given

- **Repo:** scopt/scopt (1446★)
- **PR:** https://github.com/scopt/scopt/pull/379
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +13 -1 in 2 files
- **Languages:** Scala

## What

The fallback of an option that may be repeated was applied even if the option was given.

## How

Applies fallbacks only to options that have not occurred.

## Impact

`--tag a` gives `a` instead of `a` followed by the fallback.
