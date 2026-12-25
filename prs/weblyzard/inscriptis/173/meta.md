# Align the text of centred table cells like their annotations

- **Repo:** weblyzard/inscriptis (345★)
- **PR:** https://github.com/weblyzard/inscriptis/pull/173
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +11 -1 in 2 files
- **Languages:** Python

## What

The text of some centred table cells was one character away from its annotations.

## How

Centres the text with the format specification again, as before 2.7.4.

## Impact

The annotation covers the text for all tested widths.
