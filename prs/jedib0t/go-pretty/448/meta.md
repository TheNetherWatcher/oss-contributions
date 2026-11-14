# text: skip escape code parsing when only measuring or trimming

- **Repo:** jedib0t/go-pretty (3554★)
- **PR:** https://github.com/jedib0t/go-pretty/pull/448
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-11-06
- **Closed/merged:** 2026-11-12
- **Issue:** -
- **Diff:** +95 -5 in 5 files
- **Languages:** Go

## What

Width measuring and trimming parsed full escape sequences needlessly.

## How

Adds unexported skipParse flag to EscSeqParser so LongestLineLen, StringWidthWithoutEscSequences and Trim only track sequence boundaries; RuneWidth fast-paths ASCII; adds benchmarks and equivalence tests.

## Impact

Escaped width/LongestLineLen: ~1090 ns, 34 allocs -> ~360 ns, 1 alloc; table Render -8%, RenderLarge -10%
