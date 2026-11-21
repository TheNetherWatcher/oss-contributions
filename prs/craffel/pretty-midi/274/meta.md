# Clamp semitones_to_pitch_bend to the MIDI pitch bend range

- **Repo:** craffel/pretty-midi (1051★)
- **PR:** https://github.com/craffel/pretty-midi/pull/274
- **Type:** bug
- **Status:** open
- **Opened:** 2026-11-21
- **Closed/merged:** -
- **Issue:** craffel/pretty-midi#273
- **Diff:** +29 -1 in 2 files
- **Languages:** Python

## What

semitones_to_pitch_bend(2.0) returned 8192, one past the MIDI pitch bend limit, so writing a file with a full-range bend failed in mido with ValueError.

## How

The result is clamped to [-8192, 8191], as the docstring already promises; values inside the range are unchanged (still truncated, not rounded). Adds a unit test for the edge values and a write-and-reload test with +2/-2 semitone bends.

## Impact

Both new tests fail on main and pass with the change. Full suite: 1963 passed.
