# fix: keep the cached output as the pulse source in kde, density, regression and loess

- **Repo:** vega/vega (12056★)
- **PR:** https://github.com/vega/vega/pull/4427
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-28
- **Closed/merged:** 2026-12-03
- **Issue:** https://github.com/vega/vega/issues/4426
- **Diff:** +77 -4 in 8 files
- **Languages:** JavaScript

## What

kde, density, regression and loess returned a pulse with a null source when an update did not change their input, so a following impute or stack threw and the rest of the dataflow run was lost.

## How

Set out.source = this.value on both paths, matching what quantile already does on its no-recompute path.

## Impact

Parameter-driven filters before a density no longer abort the run; 4 new tests fail on main and pass with the fix; vega-transforms (4190) and vega-regression (58) pass.
