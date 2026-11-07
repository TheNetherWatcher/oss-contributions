# Fix dividing cell not giving compounds to the copy before processes have run

- **Repo:** Revolutionary-Games/Thrive (3840★)
- **PR:** https://github.com/Revolutionary-Games/Thrive/pull/7365
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-16
- **Issue:** -
- **Diff:** +23 -3 in 2 files
- **Languages:** C#

## What

A cell dividing before the process system ran (fresh respawn or after load) gave the daughter a bag that rejected all compounds while the parent lost half, so the daughter died.

## How

Adds a CompoundBag.AddCompound overload ignoring usefulness (still respecting capacity) and uses it in Divide in CellProperties.cs.
