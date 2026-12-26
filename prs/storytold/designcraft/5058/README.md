# Compose: a resized frame composes the story only from the text that reaches it
storytold/designcraft · https://github.com/storytold/designcraft/pull/5058 · perf · open · opened 2026-12-26

## What we did
Resizing one frame of a long linked story laid out the whole story again, even when only the last page could change. Layout restarts at the text that reaches the resized frame, and stops early when the rest falls back into place.

## How we caught it
Filed issue, claimed first.

## Why this fix
Frames also carry page numbers and text wrap, so whole frames are compared, not just sizes.

## Results
124 pages, last frame: 192 ms to 10 ms; a middle frame: 192 ms to 104 ms; the first frame is unchanged. All 886 layout tests pass.

## Outcome
Open.
