# Resolve year-less strftime formats against the current year
r1chardj0n3s/parse · https://github.com/r1chardj0n3s/parse/pull/256 · bug fix · merged · 2026-10-20 (opened 2026-10-09)

## What we did
Year-less strftime formats now resolve against the current year. We append the current year to both the input and the format before calling `strptime`. `parse("{:%m-%d}", "02-29")` and `"29 Feb"` now work in a leap year. `{:%j}` values such as 60 or 366 now map to the right date instead of being off by one day.

## How we caught it
There was no linked issue, so this was self-sourced from the code. The PR body gives the repros. `strf_date_convert` ran `strptime` first, which defaults to the non-leap year 1900, and only then swapped in the current year. That raised "day is out of range" for Feb 29 and gave wrong `%j` results. It also notes that Python 3.13+ emits a DeprecationWarning for year-less formats with a day of month (cpython#70647), and that the default is slated to change in 3.15. The session history had no extra record of how it was found.

## Why this fix
- Fixing the year before `strptime` validates the date, and resolves `%j`, in the year that is actually returned. Patching the result afterward could not do that.
- It also stops `strptime` from seeing an ambiguous year-less date, which removes the 3.13+ warning.
- Behavior is otherwise unchanged. The current year is still used, and time-only formats still return `time` objects.
- In a non-leap current year, `02-29` still raises ValueError, consistent with `{:%Y-%m-%d}` on `2023-02-29`.
- Tests pin the year through a `datetime` subclass so they don't depend on when they run. The suite also passes with `-W error::DeprecationWarning`.

## Outcome
Merged 11 days after opening. The only comment was a Codecov report, which showed all modified lines covered.
