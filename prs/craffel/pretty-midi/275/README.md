# Store tick-to-time mapping per tempo segment instead of per tick
craffel/pretty-midi · https://github.com/craffel/pretty-midi/pull/275 · performance · open · opened 2026-11-22

## What we did
PrettyMIDI kept a float64 array with one entry per tick for its lifetime: 65-80% of a loaded object's memory and pickle at 384-960 tpb (issue #133). Store (start tick, start time, scale) per tempo segment with identical arithmetic; bisect lookups; vectorized per-track conversion on load; lazy dense private attr for mirdata/ADTOF; __setstate__ for old pickles.

## How we caught it
Found by a memory-focused agent profiling loaded objects in a repo we'd contributed to; verified time_to_tick semantics and reran 1961 tests.

## Why this fix
Times are piecewise linear in ticks, so one row per tempo change carries all the information the dense array had.

## Results
Retained -66/-69% on high-res files, peak load -51%, pickles ~7x smaller, 200 files in RAM 1.17 GB -> 418 MB; runtime unchanged; 86k equivalence checks identical.

## Outcome
Open, awaiting review.
