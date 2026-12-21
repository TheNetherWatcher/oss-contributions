# Fix #7213: Every API request writes to the API key's row twice
danbooru/danbooru · https://github.com/danbooru/danbooru/pull/7369 · performance · open · opened 2026-12-21

## What we did
API requests could update the API key's row twice, so parallel scripts sharing one key contended on it. Everything is saved in one update, and the last used time and IP only once a minute or when the IP changes. Every use is still counted.

## How we caught it
Open issue in the tracker.

## Why this fix
It follows the fix the issue suggests, and a changed IP is never hidden by the one minute limit.

## Results
2 updates become 1 on first use or when the IP changes; repeat requests already wrote once. Related tests pass except two that also fail on master locally. Full suite not run.

## Outcome
Open, awaiting review.
