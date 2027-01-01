# Make unbreakable() and offset_rendering() faster in long documents

- **Repo:** py-pdf/fpdf2 (1563★)
- **PR:** https://github.com/py-pdf/fpdf2/pull/2524
- **Type:** performance
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +75 -0 in 3 files
- **Languages:** Python

## What

Each unbreakable() block copies the whole document so that it can be undone, and the default deep copy of the pages and their resources took most of the time in long documents.

## How

Give PDFPage and ResourceCatalog their own __deepcopy__, as the project already did for fonts. The copies stay fully independent.

## Impact

With one block per paragraph, 89 pages go from 1.43 s to 0.74 s and 432 pages from 21.4 s to about 5.9 s, with identical PDF files.
