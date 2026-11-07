# fix(analyzer): exclude isolated modules from coupling averages

- **Repo:** ludo-technologies/pyscn (1101★)
- **PR:** https://github.com/ludo-technologies/pyscn/pull/854
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-16
- **Closed/merged:** 2026-10-29
- **Issue:** ludo-technologies/pyscn#850
- **Diff:** +85 -16 in 5 files
- **Languages:** Go

## What

Fully isolated modules (Ca+Ce=0) got instability 0 / distance 1, dragging up average MSD and being flagged high risk, so decoupled packages scored worse than import chains.

## How

Adds analyzer.IsIsolatedModule and excludes isolated modules from MainSequenceDeviation and AverageInstability in calculateSystemMetrics; docs and tests updated.
