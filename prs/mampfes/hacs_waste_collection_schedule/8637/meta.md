# feat(source_shell): keep current year when only next year is offered

- **Repo:** mampfes/hacs_waste_collection_schedule (2384★)
- **PR:** https://github.com/mampfes/hacs_waste_collection_schedule/pull/8637
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-12-21
- **Closed/merged:** 2026-12-21
- **Issue:** mampfes/hacs_waste_collection_schedule#8401
- **Diff:** +189 -1 in 5 files
- **Languages:** Python

## What

When a provider starts publishing only next year's dates in December, a successful fetch wiped the remaining collections of this year.

## How

An opt-in `KEEP_CURRENT_YEAR` source flag keeps them from the previous fetch until December 31. It is on for the Harburg source only.

## Impact

Five new tests fail without the change. Main suite, offline replays and source component tests pass. Not tested against the live Harburg site.
