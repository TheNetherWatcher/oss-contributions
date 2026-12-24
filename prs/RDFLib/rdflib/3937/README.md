# perf: read long N-Triples and N-Quads lines in linear time
RDFLib/rdflib · https://github.com/RDFLib/rdflib/pull/3937 · performance · open · opened 2026-12-24

## What we did
The N-Triples line reader searched from the start of the line again for every 2048 characters. Searches only the newest chunk and joins the chunks at the end.

## How we caught it
Found by reading the source and measuring it; no existing report found.

## Why this fix
Keeps the reader's structure and behaviour.

## Results
1 MB literal: 2.27 s to 0.015 s. Same lines on 600,000 random inputs.

## Outcome
Open, awaiting review.
