# scanner: keep \r\n together when it spans two reads
asticode/go-astisub · https://github.com/asticode/go-astisub/pull/173 · bug · open · opened 2026-12-24

## What we did
Subtitle files with \r\n line endings could lose or gain a line when a \r\n fell across two 4 KB reads, with no error. The scanner asks for more data when \r is the last byte it has, unless the input has ended.

## How we caught it
Found by reading the source and reproducing it; no existing report found.

## Why this fix
It keeps the existing split function and \r-only support, and only changes the one ambiguous case.

## Results
New one-byte-at-a-time test fails before and passes after. Full suite passes.

## Outcome
Open, awaiting review.
