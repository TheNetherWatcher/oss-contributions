# Speed up remove_invalid_notes and pitch bends in synthesize
craffel/pretty-midi · https://github.com/craffel/pretty-midi/pull/269 · performance · merged · opened 2026-11-01, merged 2026-11-04

## What we did
We removed two quadratic loops in `Instrument` without changing the output.
- `remove_invalid_notes` used to call `self.notes.remove(note)` once per invalid note, and each call scans the list. It now filters in one pass and assigns back with `self.notes[:]`, so existing references to `instrument.notes` still see the change.
- `synthesize` used to check every pitch bend against every note. It now builds the sorted list of bend positions once and slices each note's bends out with `bisect`.

## How we caught it
Self-sourced, by reading the hot loops. There was no linked issue. We timed them on synthetic inputs and found they scaled badly.

## Why this fix
The PR measured these times, before and after:
- `remove_invalid_notes`, 80,000 notes: 3.49 s down to 0.0018 s.
- `synthesize`, 5,000 notes with 20,000 bends: 4.10 s down to 0.75 s.

We kept the per-bend offset code as is, so the waveform stays identical. The slice assignment avoids rebinding the list, which would break callers holding a reference. Before submitting, we compared old and new code on 20,000 random instruments: zero and negative durations, a note listed twice, and bends exactly on note boundaries. The surviving notes, waveform arrays, dtype and exceptions all matched.

Maintainer craffel said he couldn't see the regression code and asked for tests that compare the new code to the legacy code. We added verbatim copies of the old `remove_invalid_notes` and `synthesize` to `tests/test_instrument.py`. They are compared against the new code on seeded random instruments. We also added tests for list identity and ordering, and for phase continuity across pitch bends.

## Outcome
Merged after the comparison tests were added (+184/-19). craffel's reply was "Thanks!".
