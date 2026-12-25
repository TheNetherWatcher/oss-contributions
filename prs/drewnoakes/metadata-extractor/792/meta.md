# Fix bitrates and frame sizes of MPEG-2 audio in Mp3Reader

- **Repo:** drewnoakes/metadata-extractor (2856★)
- **PR:** https://github.com/drewnoakes/metadata-extractor/pull/792
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** unfiled
- **Diff:** +118 -15 in 2 files
- **Languages:** Java

## What

MPEG-2 audio files were shown with the wrong bitrate and frame size, often double the real value.

## How

The bitrate table has the values of the standard, and the frame size uses the right formula per layer.

## Impact

Bitrates and frame sizes of five generated files now match ffprobe. The full build passes on Java 8.
