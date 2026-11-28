# perf(html): stream tokens line by line instead of materialising all lines

- **Repo:** alecthomas/chroma (5085★)
- **PR:** https://github.com/alecthomas/chroma/pull/1528
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-11-22
- **Closed/merged:** 2026-11-22
- **Issue:** -
- **Diff:** +66 -7 in 2 files
- **Languages:** Go

## What

The HTML formatter collected every token into a slice and then SplitTokensIntoLines built a second copy grouped by line, both alive for the whole render even though output is written one line at a time (1 MB Go file: lexing peaks ~4.8 MB, formatting ~27 MB).

## How

A forEachLine helper splits lines exactly like SplitTokensIntoLines but reuses one line buffer. Without line numbers Format streams tokens straight from the lexer; with line numbers tokens are still collected for the padding width but lines are counted, not copied. writeHTML takes the token sequence and line count; no public API change.

## Impact

Peak live heap on real Go source (median of 5), default options: 64 KB 2.86 -> 1.72 MB, 256 KB 7.23 -> 2.39 MB, 1 MB 26.98 -> 4.85 MB (-82%); classes + line numbers 1 MB 27.03 -> 24.84 MB (-8%). Runtime unchanged within noise. 36,113 outputs byte-identical to master. Behaviour difference: without line numbers a mid-stream lexer panic may leave partial HTML written before the error is returned.
