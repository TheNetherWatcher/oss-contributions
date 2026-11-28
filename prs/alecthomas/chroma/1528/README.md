# perf(html): stream tokens line by line instead of materialising all lines
alecthomas/chroma · https://github.com/alecthomas/chroma/pull/1528 · performance · closed-unmerged · opened 2026-11-22

## What we did
The HTML formatter collected every token into a slice and then SplitTokensIntoLines built a second copy grouped by line, both alive for the whole render even though output is written one line at a time (1 MB Go file: lexing peaks ~4.8 MB, formatting ~27 MB). A forEachLine helper splits lines exactly like SplitTokensIntoLines but reuses one line buffer. Without line numbers Format streams tokens straight from the lexer; with line numbers tokens are still collected for the padding width but lines are counted, not copied. writeHTML takes the token sequence and line count; no public API change.

## How we caught it
Self-directed hot-path scout: read the HTML formatter and noticed it collects every token, then builds a second copy grouped by line, and confirmed with heap measurements on real Go source.

## Why this fix
Output is written line by line, so only one line ever needs to be live; the line-number case needs the total count, so it keeps the slice.

## Results
Peak live heap on real Go source (median of 5), default options: 64 KB 2.86 -> 1.72 MB, 256 KB 7.23 -> 2.39 MB, 1 MB 26.98 -> 4.85 MB (-82%); classes + line numbers 1 MB 27.03 -> 24.84 MB (-8%). Runtime unchanged within noise. 36,113 outputs byte-identical to master. Behaviour difference: without line numbers a mid-stream lexer panic may leave partial HTML written before the error is returned.

## Outcome
Closed without merging. alecthomas thanked us for the measurements and output-equivalence testing, and landed a similar change himself in 9d60314 (stream without line numbers, buffer only when the line count is needed) by changing chroma internals instead.
