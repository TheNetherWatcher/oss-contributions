# Drop a freed captive's item where it is beckoned or teleported to

- **Repo:** tmewett/BrogueCE (1520★)
- **PR:** https://github.com/tmewett/BrogueCE/pull/969
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-30
- **Closed/merged:** 2026-12-05
- **Issue:** tmewett/BrogueCE#959
- **Diff:** +7 -5 in 2 files
- **Languages:** C

## What

Beckoning or teleporting a captive freed it but left its held item on the old tile (behind a cage).

## How

In Items.c, calls freeCaptive() after the monster moves in beckonMonster() and the teleport path so the item drops at the new location; adds change note.
