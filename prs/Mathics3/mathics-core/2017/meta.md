# Riffle: insert a non-list separator only between elements

- **Repo:** Mathics3/mathics-core (1224★)
- **PR:** https://github.com/Mathics3/mathics-core/pull/2017
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-16
- **Closed/merged:** 2026-10-17
- **Issue:** Mathics3/mathics-core#2003
- **Diff:** +29 -8 in 4 files
- **Languages:** Python

## What

Riffle[{a}, x] returned {a, x}; Wolfram returns {a}.

## How

Non-list separators are inserted only between elements instead of passing [sep] to riffle_lists; list separators unchanged; tests added.
