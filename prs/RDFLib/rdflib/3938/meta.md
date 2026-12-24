# perf: build RDF/XML XMLLiterals once instead of once per child

- **Repo:** RDFLib/rdflib (2586★)
- **PR:** https://github.com/RDFLib/rdflib/pull/3938
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-24
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +39 -10 in 2 files
- **Languages:** Python

## What

The RDF/XML parser built a new XMLLiteral, parsing all its XML again, for every child element.

## How

Collects the text and creates the literal once when the property ends.

## Impact

800 paragraphs: 8.4 s to 0.015 s. Ill-typed literals now keep their text as collected.
