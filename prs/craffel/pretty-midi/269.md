# Speed up remove_invalid_notes and pitch bends in synthesize

- **Repo:** craffel/pretty-midi (1049★)
- **PR:** https://github.com/craffel/pretty-midi/pull/269
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-01
- **Closed/merged:** 2026-11-04
- **Issue:** -
- **Diff:** +184 -19 in 2 files
- **Languages:** Python

## What

remove_invalid_notes was quadratic and synthesize scanned every pitch bend per note.

## How

remove_invalid_notes keeps valid notes in one pass with self.notes[:] = ...; synthesize builds a sorted list of bend positions once and slices per note with bisect; output identical.

## Impact

remove_invalid_notes 80k notes: 3.49 s -> 0.0018 s; synthesize 5k notes/20k bends: 4.10 s -> 0.75 s
