# Pick the bytes2human unit after rounding

- **Repo:** mahmoud/boltons (6943★)
- **PR:** https://github.com/mahmoud/boltons/pull/525
- **Type:** bug
- **Status:** closed-unmerged
- **Opened:** 2026-10-02
- **Closed/merged:** 2026-10-25
- **Issue:** mahmoud/boltons#524
- **Diff:** +8 -2 in 2 files
- **Languages:** Python

## What

bytes2human picks the wrong unit near boundaries, e.g. 1048575 gives '1024K'. PR closed without merging.

## How

Loop condition now chooses the unit after rounding to ndigits, so 1048575 -> '1M'; updates one existing test assertion ('1.0M') and adds a boundary case.
