# fix: find distant BYMONTHDAY and BYYEARDAY dates in sub-daily rules

- **Repo:** ical4j/ical4j (846★)
- **PR:** https://github.com/ical4j/ical4j/pull/1031
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-21
- **Closed/merged:** -
- **Issue:** ical4j/ical4j#1030
- **Diff:** +85 -14 in 5 files
- **Languages:** Java, Groovy

## What

Hourly, minutely and secondly calendar rules limited to a day of the month or year returned no dates when the next match was over 1,000 steps away.

## How

The existing skip-ahead now covers BYMONTHDAY and BYYEARDAY, negative BYYEARDAY values match, impossible rules end the search, and two DST problems in the skip-ahead are fixed.

## Impact

10 of 13 new cases fail without the fix. Full check passes. 750 random rules against python-dateutil: 353 differed before, none after.
