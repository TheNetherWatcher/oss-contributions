# Fix bitrates and frame sizes of MPEG-2 audio in Mp3Reader
drewnoakes/metadata-extractor · https://github.com/drewnoakes/metadata-extractor/pull/792 · bug · open · opened 2026-12-25

## What we did
MPEG-2 audio files were shown with the wrong bitrate and frame size, often double the real value. The bitrate table has the values of the standard, and the frame size uses the right formula per layer.

## How we caught it
Found by reading the reader against the MP3 format.

## Why this fix
The table had repeated the MPEG-1 columns, with a typo of 28 for 288.

## Results
Bitrates and frame sizes of five generated files now match ffprobe. The full build passes on Java 8.

## Outcome
Open.
