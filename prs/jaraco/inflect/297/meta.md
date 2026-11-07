# Raise BadNumValueError from number_to_words for inf and nan

- **Repo:** jaraco/inflect (1082★)
- **PR:** https://github.com/jaraco/inflect/pull/297
- **Type:** bug
- **Status:** open
- **Opened:** 2026-10-24
- **Closed/merged:** -
- **Issue:** jaraco/inflect#296
- **Diff:** +27 -0 in 3 files
- **Languages:** Python

## What

number_to_words returned 'zero' for inf, -inf and nan.

## How

Raises BadNumValueError for non-finite numeric input (floats and Decimals), matching number_to_currency and num; adds test and newsfragment.
