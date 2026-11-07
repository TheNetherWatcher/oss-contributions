# perf(twwidth): skip grapheme walk for printable ASCII
olekukonko/tablewriter · https://github.com/olekukonko/tablewriter/pull/356 · performance · open · opened 2026-11-07

## What we did
A recent change (#339) routed every width check through a grapheme-cluster walk, making plain-ASCII table cells ~1.8x slower than before. Strings made only of printable ASCII skip the grapheme walk and return their byte length; anything with tabs, control chars, newlines or non-ASCII still takes the full path. Truncation shares the code path. Test checks shortcut == full path in all four settings combinations.

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
For printable ASCII, display width equals byte length by definition, so the grapheme walk can't change the answer. Keeping the guard narrow (printable ASCII only) avoids reopening the bugs #339 fixed.

## Results
Short ASCII uncached 148 -> 16 ns, long ASCII 2117 -> 206 ns (faster than before #339 too); cache-miss case 319 -> 180 ns.

## Outcome
Open, awaiting review.
