# progress: promote unit on rounding and handle negative values in FormatNumber
jedib0t/go-pretty · https://github.com/jedib0t/go-pretty/pull/443 · bug fix · open (no maintainer response yet) · opened 2026-10-30

## What we did
We fixed two display bugs in `progress.FormatNumber` and `FormatBytes`, which also back `UnitsDefault`, `UnitsBytes` and the currency units. Values that round up to `1000.00` now move to the next unit, so 999999 prints `1.00M` instead of `1000.00K`. The unit is now chosen from the absolute value, so -1500000 prints `-1.50M` instead of raw digits. The top unit is unchanged.

## How we caught it
Self-sourced. We read `progress/units.go` and filed issue #441 ourselves with a repro, then opened this PR against it. The behaviour followed from the code: the unit was picked with `value >= unitScale` and then printed with `%.2f`.

## Why this fix
Both bugs have one root cause: unit selection ignored the sign and ignored the rounding done at print time. Comparing with the absolute value fixes negatives. Checking whether the value rounds to 1000.00 in the chosen unit, and moving up one unit if so, fixes the rollover. We added tests for 999999 and 999999999, for negatives, and for `math.MinInt64`, where float conversion avoids negating the integer. Coveralls reported 100% coverage and SonarQube's quality gate passed.

## Outcome
Open. Only CI bots have commented so far.
