# Use towncrier for changelog entries
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/620 · tooling / process · merged · 2026-11-01

## What we did
Each change now adds its own fragment file in `changelog.d/` instead of editing `docs/changes.rst`. At release time `towncrier build` assembles a version section in `docs/changes.rst` and deletes the fragments. We moved the 25 existing unreleased entries into fragments, pinned `towncrier` in the dev group, and updated AGENTS.md and DEVELOPING.md.

## How we caught it
Repeated merge conflicts on `docs/changes.rst` across our open PRs. On #606 the maintainer said the conflicts would be a continued annoyance and that a better way of handling the file might be needed. Our local notes record that ten open PRs all appended to the same place in the file, and every merge broke the others.

## Why this fix
Separate files mean PRs can't conflict on the changelog. We checked that `towncrier build --draft` reproduces the existing entries exactly, and ran a real build on a copy. The docs build passed with `-W` before and after. The PR admitted one trade-off: unreleased changes no longer show on the docs site until a release. It suggested `sphinxcontrib-towncrier` as a later fix. The maintainer's review asked for an `ignore` setting so wrongly named fragments are rejected instead of silently skipped, a draft build in the style check, and a DEVELOPING.md note that the version must be bumped before building.

## Outcome
Merged 2026-11-01. The maintainer applied his own suggestions to the branch, merged main, and moved the new entries from #583 and #621 into fragments, so the other waiting PRs could proceed.
