# fix(doc-drift): resolve GitHub's suffixed anchors for repeated headings
repowise-dev/repowise · https://github.com/repowise-dev/repowise/pull/3256 · bug fix · merged · opened 2026-10-10, merged 2026-10-11

## What we did
GitHub gives repeated headings numbered anchors: the second `## Usage` becomes `#usage-1`, the third `#usage-2`. The doc-drift anchor resolver only registered one slug per heading, so links to the numbered forms were flagged as `anchor_no_heading`. We now register those suffixed anchors, and setext headings share the same counter. Explicit HTML ids are left out of the counter, as on GitHub.

## How we caught it
Issue #3223, filed by a maintainer (RaghavChamadiya). It described the symptom and suggested counting repeats. We commented that we would take it.

## Why this fix
The issue suggested a plain repeat count. We instead mirrored github-slugger's bookkeeping. A naive count goes wrong when a suffixed slug collides with a literal heading. For example, `## Usage 1` already owns `usage-1`, so the next repeated `## Usage` has to become `usage-2`, and a repeated `## Usage 1` becomes `usage-1-1`. The helper bumps the counter until it finds a free slug.

Two new tests in `tests/unit/doc_drift/test_resolver.py` cover this. One checks that `usage`, `usage-1` and `usage-2` resolve and `usage-3` is missing. The other covers the literal-heading collision. The PR notes 22 `tests/unit` failures on macOS that are identical on `main` without the change. The doc-drift baseline check still passes.

## Outcome
Merged within a day. The maintainer approved it, saying the github-slugger bookkeeping makes it correct and not just usually right, and that the collision test pins the case a naive counter gets wrong.
