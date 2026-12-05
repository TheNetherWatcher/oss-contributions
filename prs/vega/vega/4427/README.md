# fix: keep the cached output as the pulse source in kde, density, regression and loess
vega/vega · https://github.com/vega/vega/pull/4427 · bug · merged · opened 2026-11-28

## What we did
Set out.source = this.value on both paths, matching what quantile already does on its no-recompute path.

## How we caught it
Picked from a label search: issue #4426 had a clear repro and named the cause in KDE.js; we checked the other transforms with the same fork-with-NO_SOURCE pattern and found the same gap in four of them.

## Why this fix
One line per transform, consistent with an existing transform in the same package, and covers every transform the issue listed rather than only KDE.

## Results
New per-transform tests pass; before the fix they fail (null source).

## Outcome
Merged on 2026-12-03.