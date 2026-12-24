# perf: read long N-Triples and N-Quads lines in linear time

- **Repo:** RDFLib/rdflib (2586★)
- **PR:** https://github.com/RDFLib/rdflib/pull/3937
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +39 -10 in 2 files
- **Languages:** Python

## What

The N-Triples line reader searched from the start of the line again for every 2048 characters.

## How

Searches only the newest chunk and joins the chunks at the end.

## Impact

1 MB literal: 2.27 s to 0.015 s. Same lines on 600,000 random inputs.
