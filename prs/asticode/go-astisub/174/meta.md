# srt, ssa, webvtt: return scanner errors

- **Repo:** asticode/go-astisub (734★)
- **PR:** https://github.com/asticode/go-astisub/pull/174
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +48 -0 in 4 files
- **Languages:** Go

## What

The SRT, SSA and WebVTT readers ignored scanner errors, so a failed read or a line over 64 KB cut the file short with no error.

## How

All three return the scanner error, wrapped so errors.Is works.

## Impact

New test covers both cases in all three formats, fails before and passes after. Full suite passes.
