# Fix: Keep the URI scheme of ORGANIZER and ATTENDEE values
ical-org/ical.net · https://github.com/ical-org/ical.net/pull/1069 · bug · open · opened 2026-12-24

## What we did
ORGANIZER and ATTENDEE values were forced to mailto:, which changed https addresses and failed the whole calendar for urn:uuid ones. mailto: is only added when the value has no scheme. Both converters share one helper.

## How we caught it
Found by reading the source and reproducing it; no existing report found.

## Why this fix
RFC 5545 allows any URI as a calendar address, and bare email addresses still get mailto:.

## Results
Five of the eight new test cases fail before. Full suite passes on net10.0; net8.0 and net48 not run locally.

## Outcome
Open, awaiting review.
