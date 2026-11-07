# Docs: mention that findUnusedCode is on by default in v6
vimeo/psalm · https://github.com/vimeo/psalm/pull/12085 · docs · merged · opened 2026-10-02, merged 2026-10-07

## What we did
We added a short note to the configuration docs saying `findUnusedCode` has been on by default since Psalm 6. The note says unused-code issues show up without `--find-unused-code` or `--find-dead-code`, and how to turn it off. We also documented the `true` defaults for `findUnusedBaselineEntry` and `findUnusedIssueHandlerSuppression`. The `--find-unused-code` help text now points to the config option.

## How we caught it
It came from an existing issue (#11200) filed by someone else. The reporter saw PossiblyUnusedMethod errors without passing `--find-dead-code`. A commenter replied that the default changed in v6 but the docs still looked like they said otherwise. A maintainer (orklah) said the change was made in PR #10040 and added to UPGRADING.md, but the main docs did not follow, and invited a docs PR.

## Why this fix
The behaviour is intentional, so no code change was needed. The gap was discoverability, and we fixed it where users look: the config page and CLI help. Change size: 6 additions and 3 deletions across the docs and the help string. The config page already stated the `true` default, per our PR text. That is why the note focuses on the v6 change and the opt-out. No tests; docs and help text only.

## Outcome
Merged on 2026-10-07. No review comments, and it closed #11200.
