# Resolve year-less strftime formats against the current year

- **Repo:** r1chardj0n3s/parse (1798★)
- **PR:** https://github.com/r1chardj0n3s/parse/pull/256
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-09
- **Closed/merged:** 2026-10-20
- **Issue:** -
- **Diff:** +35 -2 in 2 files
- **Languages:** Python

## What

Year-less strftime formats like %m-%d '02-29' or %j '366' raised or gave wrong dates because strptime defaulted to non-leap 1900.

## How

strf_date_convert now resolves year-less formats against the current year before/while parsing instead of fixing the year after strptime; tests added.
