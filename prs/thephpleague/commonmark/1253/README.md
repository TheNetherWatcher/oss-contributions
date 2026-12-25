# Remove a fixed indentation from the lines of a footnote
thephpleague/commonmark · https://github.com/thephpleague/commonmark/pull/1253 · bug · open · opened 2026-12-25

## What we did
The first indented line of a footnote set how much indentation all its lines lost, so later lines could lose text. Removes four columns from every line.

## How we caught it
Found by reading the footnote parser; not reported before.

## Why this fix
A fixed width is what GitHub's renderer uses and what the footnote spec in the repo describes.

## Results
`normal paragraph` is no longer rendered as `rmal paragraph`; code blocks at the start of a footnote are kept. Same blocks as GitHub's renderer for the test document.

## Outcome
Open.
