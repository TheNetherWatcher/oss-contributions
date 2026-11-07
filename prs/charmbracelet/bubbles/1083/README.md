# perf(viewport): cache line widths for soft wrapping
charmbracelet/bubbles · https://github.com/charmbracelet/bubbles/pull/1083 · performance · open · 2026-11-06

## What we did
With `SoftWrap` on, the viewport now measures each content line's display width once, on first use after the content changes, and reuses it until the next `SetContent`/`SetContentLines`. On a 10,000-line document, scroll plus render dropped from 34.5-55.6 ms to 0.27-0.30 ms (-99.5%, benchstat n=8, M4 Pro). We also added a doc note that the slice passed to `SetContentLines` must not be changed afterwards.

## How we caught it
Self-sourced, from reading the viewport code. `calculateLine` measured every line's width several times per keypress (`maxYOffset`, `ScrollPercent`, `visibleLines`). Our notes record the estimate of 130-200x per keypress. We then wrote a new `BenchmarkSoftWrapScroll` to confirm it.

## Why this fix
Only raw line widths are cached, so width, gutter and frame changes need no invalidation, because wrap height is still computed from the current `maxWidth()`. The cache is lazy and held by pointer with a `sync.Once`. That lets value receivers like `View` fill it, and a model copied before a content change keeps its own widths. It is reset in `SetContentLines`. With `SoftWrap` off, nothing is measured. Because it is lazy, it composes with open PR #1079, which makes the longest-line measurement lazy. We tested main plus both PRs and the output was identical. Checks:
- `TestSoftWrapLineWidthCache` fails if the reset is removed.
- A throwaway differential test against `main` ran 90,000 random operations with byte-identical views and state.
- `go test`, `go test -race ./viewport/` and `go vet` pass.
- Existing `BenchmarkView` cases show no significant change.

## Outcome
Open. No reviews or comments yet.
