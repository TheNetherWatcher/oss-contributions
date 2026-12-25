# Fix code blocks at the start of a list item gaining spaces
thephpleague/html-to-markdown · https://github.com/thephpleague/html-to-markdown/pull/315 · bug · open · opened 2026-12-25

## What we did
Every line of a code block at the start of a list item gained spaces. Indents the lines by the length of the list marker for such items.

## How we caught it
Found by converting HTML and rendering the result; not reported before.

## Why this fix
The contents of a list item start right after its marker. Custom markers keep the old way, because the review showed that code could become HTML there.

## Results
The code is the same after rendering the Markdown, in nine combinations of lists, quotes and code blocks.

## Outcome
Open.
