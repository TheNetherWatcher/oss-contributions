# Fix intcomma returning scientific notation for large floats

- **Repo:** python-humanize/humanize (766★)
- **PR:** https://github.com/python-humanize/humanize/pull/432
- **Type:** bug
- **Status:** open
- **Opened:** 2026-10-02
- **Closed/merged:** -
- **Issue:** python-humanize/humanize#431
- **Diff:** +14 -0 in 3 files
- **Languages:** Python

## What

intcomma returned values like 1e+16 for large (or tiny) floats instead of a grouped number.

## How

When a float's string form uses an exponent, formats via Decimal(str(value)) and keeps trailing .0; ints and ordinary floats unchanged; tests added incl. de_DE.
