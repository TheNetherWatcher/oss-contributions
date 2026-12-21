# fix: find distant BYMONTHDAY and BYYEARDAY dates in sub-daily rules
ical4j/ical4j · https://github.com/ical4j/ical4j/pull/1031 · bug · open · opened 2026-12-21

## What we did
Hourly, minutely and secondly calendar rules limited to a day of the month or year returned no dates when the next match was over 1,000 steps away. The existing skip-ahead now covers BYMONTHDAY and BYYEARDAY, negative BYYEARDAY values match, impossible rules end the search, and two DST problems in the skip-ahead are fixed.

## How we caught it
Self-sourced by reading the recurrence search and comparing with python-dateutil; not filed before, so we opened the issue with the PR.

## Why this fix
It extends the skip-ahead the project already had and reuses its own rule filters.

## Results
10 of 13 new cases fail without the fix. Full check passes. 750 random rules against python-dateutil: 353 differed before, none after.

## Outcome
Open, awaiting review.
