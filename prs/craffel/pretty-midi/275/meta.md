# Store tick-to-time mapping per tempo segment instead of per tick

- **Repo:** craffel/pretty-midi (1051★)
- **PR:** https://github.com/craffel/pretty-midi/pull/275
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-22
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +100 -51 in 1 file
- **Languages:** Python

## What

PrettyMIDI kept a float64 array with one entry per tick for its lifetime: 65-80% of a loaded object's memory and pickle at 384-960 tpb (issue #133).

## How

Store (start tick, start time, scale) per tempo segment with identical arithmetic; bisect lookups; vectorized per-track conversion on load; lazy dense private attr for mirdata/ADTOF; __setstate__ for old pickles.

## Impact

Retained -66/-69% on high-res files, peak load -51%, pickles ~7x smaller, 200 files in RAM 1.17 GB -> 418 MB; runtime unchanged; 86k equivalence checks identical.
