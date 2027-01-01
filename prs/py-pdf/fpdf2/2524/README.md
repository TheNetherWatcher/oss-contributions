# Make unbreakable() and offset_rendering() faster in long documents
py-pdf/fpdf2 · https://github.com/py-pdf/fpdf2/pull/2524 · performance · open · opened 2027-01-01

## What we did
Each unbreakable() block copies the whole document so that it can be undone, and the default deep copy of the pages and their resources took most of the time in long documents. Give PDFPage and ResourceCatalog their own __deepcopy__, as the project already did for fonts. The copies stay fully independent.

## How we caught it
Read the source looking for repeated work, then timed it with more and more blocks.

## Why this fix
Sharing finished pages would be faster still, but a block can go back to a previous page, and that change could then not be undone. The time still grows faster than the number of pages.

## Results
With one block per paragraph, 89 pages go from 1.43 s to 0.74 s and 432 pages from 21.4 s to about 5.9 s, with identical PDF files.

## Outcome
Open.
