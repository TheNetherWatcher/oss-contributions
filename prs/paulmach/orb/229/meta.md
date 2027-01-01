# encoding/wkt: fix panic on a lone opening bracket

- **Repo:** paulmach/orb (1147★)
- **PR:** https://github.com/paulmach/orb/pull/229
- **Type:** bug
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +11 -1 in 2 files
- **Languages:** Go

## What

Parsing cut-off map text such as "LINESTRING(" crashed the program.

## How

Check that anything is left after the opening bracket, and return the usual invalid-data error if not.

## Impact

No crash; the two new test cases crash the old code. 40 seconds of random input found no other crashes.
