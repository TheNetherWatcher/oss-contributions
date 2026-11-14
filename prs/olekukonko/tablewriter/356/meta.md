# perf(twwidth): skip grapheme walk for printable ASCII

- **Repo:** olekukonko/tablewriter (4823★)
- **PR:** https://github.com/olekukonko/tablewriter/pull/356
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-07
- **Closed/merged:** 2026-11-07
- **Issue:** -
- **Diff:** +45 -0 in 2 files
- **Languages:** Go

## What

A recent change (#339) routed every width check through a grapheme-cluster walk, making plain-ASCII table cells ~1.8x slower than before.

## How

Strings made only of printable ASCII skip the grapheme walk and return their byte length; anything with tabs, control chars, newlines or non-ASCII still takes the full path. Truncation shares the code path. Test checks shortcut == full path in all four settings combinations.

## Impact

Short ASCII uncached 148 -> 16 ns, long ASCII 2117 -> 206 ns (faster than before #339 too); cache-miss case 319 -> 180 ns.
