# fix(web): round percent unit values like other units
oxynote/oxynote · https://github.com/oxynote/oxynote/pull/527 · bug · merged · opened 2026-11-28

## What we did
Sent both percent units through the same rounding helper the other units use, so ratios like 0.57 show `57%` instead of `56.99999999999999%` and the block's Decimal places applies.

## How we caught it
Filed issue #519 after seeing the noise in a gauge; the maintainer assigned it after a short plan in the issue.

## Why this fix
The rounding helper already existed and every caller already passed the decimal count, so a two-line change in the formatter fixes the gauge, tooltip and bar/line labels at once.

## Results
Issue values (0.57, 0.07, 0.29) and a 0-100 float sum render clean; configured decimals honoured for both units.

## Outcome
Merged on 2026-12-18.
