# Fix floor and ceil precision errors for float inputs

- **Repo:** dgilland/pydash (1450★)
- **PR:** https://github.com/dgilland/pydash/pull/294
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-17
- **Issue:** dgilland/pydash#291
- **Diff:** +39 -5 in 3 files
- **Languages:** Python

## What

floor and ceil return wrong values for floats due to precision errors (floor(0.29, 2) == 0.28).

## How

For float inputs floor/ceil shift the decimal point on the float's shortest repr using Decimal.scaleb (exact) instead of multiplying by 10**precision; ints, Decimals and non-finite floats keep the old path.
