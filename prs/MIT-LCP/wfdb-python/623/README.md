# Plot annotations outside the signal (fixes #344)
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/623 · bug fix · merged · opened 2026-11-01, merged 2026-11-01

## What we did
`plot_items` and `plot_wfdb` raised an IndexError for annotations after the end of the signal, and silently drew annotations before the start at values from the end of the signal (negative indexing). Both now plot at zero, as already happens for channels without a signal, and the x range extends to include them. A warning now suggests `shift_samps=True` in `rdann`.

## How we caught it
Linked issue #344, filed by another contributor (bemoody). It asks to either hide or plot-at-zero annotations outside the signal range.

## Why this fix
We took the issue's second option, plotting at zero, as the smallest change that stops the crash. Hiding them would need a new argument and the issue leaves the default open; we offered to add one. A bounds check replaces the old try/except. Maintainer review changed the final version in two ways:
- Use `np.floor` instead of truncation when annotation and signal frequencies differ, so a negative sample cannot map to index 0. We added a test with different frequencies.
- Add a warning, because the old error was the only hint about forgetting `shift_samps=True`; without it, shifted beats would look valid. We added a test that no warning appears when all annotations are inside.

We also moved the changelog entry to `changelog.d/` after merging `main`.

## Outcome
Merged by the maintainers on 2026-11-01 after the review changes above.
