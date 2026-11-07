# text: skip escape code parsing when only measuring or trimming
jedib0t/go-pretty · https://github.com/jedib0t/go-pretty/pull/448 · performance · open · 2026-11-06

## What we did
`LongestLineLen`, `StringWidthWithoutEscSequences` and `Trim` only need to know where escape sequences start and end. Each completed sequence still went through `ParseSeq`, which uses a map, `strings.Split`, `strings.Replace` and string copies. An unexported `skipParse` flag on `EscSeqParser` now lets these callers track boundaries only. `RuneWidth` also returns ASCII widths directly instead of calling the runewidth lookup. We added `LongestLineLen` and `Trim` benchmarks and tests.

## How we caught it
Self-sourced from a hot-path scouting round. No issue was filed. The table package calls `LongestLineLen` per cell and the width and trim helpers per line, and `progress` calls them on every render.

## Why this fix
The cost was parsing work whose result these callers discard, so we skip it at the source and keep the public API unchanged. Benchmarks (M4 Pro, benchstat, n=10): escaped width went from 1092 ns, 34 allocs to 359 ns, 1 alloc. `LongestLineLen` went from 1094 to 371 ns. `Trim` went from 1157 ns, 36 allocs to 432 ns, 3 allocs. Plain strings improved 9-10%, and table Render and RenderLarge improved 8% and 10%. Tests check that a `skipParse` parser reports the same `InSequence()` state byte by byte, across CSI, 256-colour, OSC 8 (BEL and ST), unterminated and oversized sequences. They also check all 128 ASCII runes against `runewidth` with EastAsianWidth on and off. Old and new functions gave identical output on 300k random strings. Our notes list several nearby open PRs (#447, #431, #438, #421, #429) as a reason to keep the change narrow.

## Outcome
Open. So far there is only the automated checks: the quality gate passed with 0 new issues, and coverage stayed at 100%. No maintainer feedback is recorded yet.
