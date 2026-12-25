# fix: apply BYDAY offsets that limit BYMONTHDAY or BYYEARDAY

- **Repo:** ical4j/ical4j (846★)
- **PR:** https://github.com/ical4j/ical4j/pull/1033
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-12-21
- **Closed/merged:** 2026-12-22
- **Issue:** ical4j/ical4j#1032
- **Diff:** +64 -1 in 3 files
- **Languages:** Java, Groovy

## What

Calendar rules like "the 2nd Friday, if it is the 13th" returned no dates, because numbered weekdays were ignored when combined with BYMONTHDAY or BYYEARDAY.

## How

The filter now checks each date's position in the month or year.

## Impact

All 10 new cases fail before the fix. Full check passes. 67 of 3,000 random rules still differ, from a separate bug that is already on develop.
