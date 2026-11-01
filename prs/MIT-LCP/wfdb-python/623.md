# Plot annotations outside the signal at zero

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/623
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-01
- **Closed/merged:** 2026-11-01
- **Issue:** MIT-LCP/wfdb-python#344
- **Diff:** +67 -15 in 3 files
- **Languages:** Python

## What

Annotations outside the signal range crashed plotting (after end) or plotted at wrong values via negative indexing (before start).

## How

In plot.py such annotations are plotted at zero and the x-range extends to include them, matching behavior for annotation channels with no signal; tests added.
