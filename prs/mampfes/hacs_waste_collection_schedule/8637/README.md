# feat(source_shell): keep current year when only next year is offered
mampfes/hacs_waste_collection_schedule · https://github.com/mampfes/hacs_waste_collection_schedule/pull/8637 · feature · merged · opened 2026-12-21

## What we did
When a provider starts publishing only next year's dates in December, a successful fetch wiped the remaining collections of this year. An opt-in `KEEP_CURRENT_YEAR` source flag keeps them from the previous fetch until December 31. It is on for the Harburg source only.

## How we caught it
Open issue; a collaborator posted the full design and invited a PR, and the reporter could not write one.

## Why this fix
It follows the collaborator's design. Merging for every source would keep dates that providers had cancelled.

## Results
Five new tests fail without the change. Main suite, offline replays and source component tests pass. Not tested against the live Harburg site.

## Outcome
Merged on 2026-12-21.
