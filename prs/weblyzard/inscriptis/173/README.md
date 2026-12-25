# Align the text of centred table cells like their annotations
weblyzard/inscriptis · https://github.com/weblyzard/inscriptis/pull/173 · bug · open · opened 2026-12-25

## What we did
The text of some centred table cells was one character away from its annotations. Centres the text with the format specification again, as before 2.7.4.

## How we caught it
Found by comparing annotation positions with the text; the history showed the change that caused it.

## Why this fix
The annotations were right; the text had moved in an unrelated change.

## Results
The annotation covers the text for all tested widths.

## Outcome
Open.
