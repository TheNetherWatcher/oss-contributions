# Implement join/1 for arrays in C

- **Repo:** jqlang/jq (36053★)
- **PR:** https://github.com/jqlang/jq/pull/3720
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-07
- **Closed/merged:** 2026-12-09
- **Issue:** -
- **Diff:** +34 -2 in 3 files
- **Languages:** C,jq,test

## What

jq's join/1 was defined in jq itself via reduce, building the result string by repeated concatenation.

## How

Adds a C builtin for join on arrays: one pass converts each element (strings as-is, numbers/booleans tostring, null empty, others error as before) into a growing buffer; jq-defined fallback kept for semantics; tests added.

## Impact

split-then-join on 500k paths 2.43 -> 0.71 s (3.4x); join over 500k strings 2.4x; join of 200k records 1.5-2.4x.
