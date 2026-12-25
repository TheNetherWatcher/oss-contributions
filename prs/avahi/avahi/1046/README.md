# Limit the history and suppressed jobs that incoming packets create
avahi/avahi · https://github.com/avahi/avahi/pull/1046 · performance · closed-unmerged · opened 2026-12-24

## What we did
A flood of distinct records grew the scheduler lists without limit, and each record searches them. Caps the history and suppressed jobs that incoming packets create at 256 per list.

## How we caught it
Open issue #1044, found while looking for performance work; reproduced locally first.

## Why this fix
A small cap needs no new data structure. The cache.c search is left for later.

## Results
Distinct queries: about 250 to 20 ms of CPU per packet; same-name responses only 270 to 132 ms.

## Outcome
Closed without merging on 2026-12-24.
