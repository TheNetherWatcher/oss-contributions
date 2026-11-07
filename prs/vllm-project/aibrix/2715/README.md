# Add explicit Area field for issue/PR area labels

vllm-project/aibrix · https://github.com/vllm-project/aibrix/pull/2715 · CI/automation feature · closed, unmerged · opened 2026-09-12, closed 2026-09-30

## What we did
We added an "Area" dropdown to the three Issue Forms (bug, feature, RFC) and an "Area" checklist to the PR template. The labeling bot now uses an explicit Area as the primary source for `area/*` labels. Keyword matching became a fallback that returns at most one label. For PRs, the bot applies a label only when exactly one box is checked; otherwise the path-based labeler output is left alone. We also fixed stale default form labels (`bug`, `triage`, `RFC`) to `kind/bug` and `kind/feature`, and extended the bot's `--self-test`.

## How we caught it
Not self-sourced. Maintainer googs1025 filed #2714 ("Improve issue and PR label automation"), saying the bot matched broad keywords across the whole issue body and assigned unrelated `area/*` labels. The issue proposed this template-driven direction.

## Why this fix
It follows the issue's proposal: let the reporter state intent, and use heuristics only as a fallback. Capping the fallback at one label stops multiple unrelated areas piling up. Review feedback, from bots and then googs1025, asked for more:
- "Not sure" should opt out of keyword fallback.
- Path-based labels should be kept as a union with the explicit one.
- Title and placeholder warnings should not add `triage/needs-information`.
- Area lists should have consistency checks across templates.
- Self-tests should cover label sync.
- The PR template should document the behaviour.

Whether every item was implemented before closure is not recorded.

## Outcome
Closed without merging on 2026-09-30. Collaborator googs1025 wrote that this was "already fix in other pr" and that we could reopen it. Per that comment, the work was superseded by a different PR.
