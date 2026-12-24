# Fix: Keep the URI scheme of ORGANIZER and ATTENDEE values

- **Repo:** ical-org/ical.net (987★)
- **PR:** https://github.com/ical-org/ical.net/pull/1069
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +83 -21 in 4 files
- **Languages:** C#

## What

ORGANIZER and ATTENDEE values were forced to mailto:, which changed https addresses and failed the whole calendar for urn:uuid ones.

## How

mailto: is only added when the value has no scheme. Both converters share one helper.

## Impact

Five of the eight new test cases fail before. Full suite passes on net10.0; net8.0 and net48 not run locally.
