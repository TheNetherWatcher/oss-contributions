# fix(lock): score until_expired digests in seconds, not milliseconds
zoolutions/sidekiq-unique-jobs · https://github.com/zoolutions/sidekiq-unique-jobs/pull/1041 · bug · open · opened 2026-11-22

## What we did
lock.lua scored until_expired digests as current_time + pttl, where current_time is epoch seconds and pttl is milliseconds, so entries landed about 1000x lock_ttl in the future. The reaper queries scores in seconds and never picked them up, so uniquejobs:digests grew without bound after the lock hashes had expired. Score is now current_time + pttl / 1000, the same unit the reaper uses. Adds a regression spec in the until_expired lock spec.

## How we caught it
Reported in issue #964. Reproduced with 3 rounds of 20k until_expired locks (lock_ttl 1) followed by Orphans::Reaper.

## Why this fix
The reaper compares in seconds, so the score has to be in seconds; the Redis command count is unchanged (still one ZADD).

## Results
uniquejobs:digests after each round: 20k -> 40k -> 60k before, 5.0k -> 10.9k -> 17.3k after (reaper capped by reaper_timeout 1); reaped per run 0 -> ~14k; used_memory after each reap 3.43 -> 5.54 -> 7.03 MB before, 2.82 -> 3.35 -> 3.92 MB after; drains to 0 entries (2.14 MB baseline). New spec fails before the change. 306 related examples pass, rubocop clean. Digests already written with the inflated score are not fixed by this alone.

## Outcome
Open, awaiting review.
