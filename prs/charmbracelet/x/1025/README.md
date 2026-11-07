# perf(ansi): count printable ASCII directly in StringWidth
charmbracelet/x · https://github.com/charmbracelet/x/pull/1025 · performance · open · opened 2026-11-04

## What we did
`ansi.StringWidth` and `StringWidthWc` ran the grapheme segmenter (or a rune decode) on every printable byte, even plain ASCII. In the ground state, a printable ASCII byte followed by another ASCII byte, or by the end of the string, is always one column wide, so we now count it directly. If the next byte is non-ASCII, it goes through the existing path because it may extend the cluster.

## How we caught it
Self-sourced performance work, no linked issue. The notes record this as part of a hot-path survey; it builds on the pitfall in keycap PR #1021, which fixed the same issue in `truncate`/`wrap`.

## Why this fix
The guard on the next byte keeps correctness for keycaps (`1️⃣`), combining marks, VS16 and ZWJ after ASCII. Verification:
- New table cases for these, plus ASCII at end of string, SGR, controls, C1 bytes and invalid UTF-8.
- A fuzz test compared against a copy of the old implementation, with no differences in a 60s run.
- Benchmarks (Apple M4 Pro, interleaved, benchstat): StringWidth and 900-byte ASCII about -88%, SGR-heavy grapheme -59%, WcWidth ASCII -64%, CJK/emoji unchanged. One known regression: WcWidth on SGR-heavy input is +10%, because that path was already cheap. The grapheme path, which lipgloss uses, gets the big gains.
We dropped a Strip fast path because it lacked a differential test.

## Outcome
Open, no review or comments yet as of this writing. The repo's norm is discussion first.
