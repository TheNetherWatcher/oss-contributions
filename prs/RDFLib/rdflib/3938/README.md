# perf: build RDF/XML XMLLiterals once instead of once per child
RDFLib/rdflib · https://github.com/RDFLib/rdflib/pull/3938 · performance · open · opened 2026-12-24

## What we did
The RDF/XML parser built a new XMLLiteral, parsing all its XML again, for every child element. Collects the text and creates the literal once when the property ends.

## How we caught it
Found by reading the source and measuring it; no existing report found.

## Why this fix
Creating the literal is the slow part, so doing it once is enough.

## Results
800 paragraphs: 8.4 s to 0.015 s. Ill-typed literals now keep their text as collected.

## Outcome
Open, awaiting review.
