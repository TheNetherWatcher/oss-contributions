# Clamp semitones_to_pitch_bend to the MIDI pitch bend range
craffel/pretty-midi · https://github.com/craffel/pretty-midi/pull/274 · bug · open · opened 2026-11-21

## What we did
semitones_to_pitch_bend(2.0) returned 8192, one past the MIDI pitch bend limit, so writing a file with a full-range bend failed in mido with ValueError. The result is clamped to [-8192, 8191], as the docstring already promises; values inside the range are unchanged (still truncated, not rounded). Adds a unit test for the edge values and a write-and-reload test with +2/-2 semitone bends.

## How we caught it
Self-filed: we found it while reading the code, opened issue #273 with a reproduction, then sent this PR against it.

## Why this fix
Clamping at the conversion keeps the documented range and avoids changing behaviour for anything already valid.

## Results
Both new tests fail on main and pass with the change. Full suite: 1963 passed.

## Outcome
Open, awaiting review.
