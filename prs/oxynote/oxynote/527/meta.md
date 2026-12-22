# fix(web): round percent unit values like other units

- **Repo:** oxynote/oxynote (708★)
- **PR:** https://github.com/oxynote/oxynote/pull/527
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-28
- **Closed/merged:** 2026-12-18
- **Issue:** https://github.com/oxynote/oxynote/issues/519
- **Diff:** +25 -2 in 2 files
- **Languages:** TypeScript

## What

Metric blocks with the `percent (0-1)` unit showed floating-point noise such as `56.99999999999999%` in the gauge and tooltip, and the Decimal places setting had no effect. `percent (0-100)` had the same gap.

## How

Both percent cases in `yAxisLabelFormatter` now go through `truncToDecimals`, the same path as the time and data units, so they get automatic rounding and follow Decimal places.

## Impact

0.57 renders as `57%`, Decimal places applies to both percent units. 7 new test cases fail on main and pass with the fix; 563 metric tests, ESLint and Prettier pass.
