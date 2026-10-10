# fix(doc-drift): resolve GitHub's suffixed anchors for repeated headings

- **Repo:** repowise-dev/repowise (8084★)
- **PR:** https://github.com/repowise-dev/repowise/pull/3256
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-11
- **Issue:** repowise-dev/repowise#3223
- **Diff:** +44 -2 in 2 files
- **Languages:** Python

## What

Links to GitHub's suffixed anchors for repeated headings (#usage-1) were falsely reported as anchor_no_heading.

## How

doc_anchors registers github-slugger-style suffixes including collisions with literal headings and setext headings; resolver.py + tests.
