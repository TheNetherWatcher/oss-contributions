# srt, ssa, webvtt: return scanner errors
asticode/go-astisub · https://github.com/asticode/go-astisub/pull/174 · bug · open · opened 2026-12-24

## What we did
The SRT, SSA and WebVTT readers ignored scanner errors, so a failed read or a line over 64 KB cut the file short with no error. All three return the scanner error, wrapped so errors.Is works.

## How we caught it
Found by reading the source and reproducing it; no existing report found.

## Why this fix
Callers can now tell a partial read from a complete one. The 64 KB limit is left for the maintainer to decide.

## Results
New test covers both cases in all three formats, fails before and passes after. Full suite passes.

## Outcome
Open, awaiting review.
