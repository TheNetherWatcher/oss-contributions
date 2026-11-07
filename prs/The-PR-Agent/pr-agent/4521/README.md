# One get_languages helper instead of six copies
The-PR-Agent/pr-agent · https://github.com/The-PR-Agent/pr-agent/pull/4521 · refactor + tests · merged · opened 2026-10-30, merged same day

## What we did
Six git providers (Bitbucket Server, CodeCommit, Plain diff, Gerrit, Local, Azure DevOps) each had their own copy of the `get_languages` logic. We added a shared `GitProvider._language_percentages(paths)` helper that builds the configured filename matcher, counts recognised languages, skips empty paths and returns `{language name: percentage}`. Each provider now passes in only its own path source. That is about 114 lines removed and 47 added, plus two helper tests.

## How we caught it
The issue (#4513) was filed by maintainer IsmaelMartinez. It listed the six duplicated implementations with line ranges and the differences that had to be preserved. We picked it up from there. Our notes say issues in this repo get claimed within hours.

## Why this fix
It's a pure consolidation, so behaviour is unchanged. Each provider keeps its own file source, the early `{}` in Azure when there's no target commit, and the `@cache_languages` decorators where they already were. Gerrit and Local now also skip empty names, but a tree blob always has one. The comment explaining why keys are language names rather than extensions moved into the helper's docstring. Existing tests are untouched. Validation as reported in the PR: 15,620 unit tests passed, ruff clean on touched files, and no live provider run. Not recorded: other designs considered. From the diff, a helper on the base class was the lowest-risk option, since the providers differ only in where paths come from.

## Outcome
Merged within hours. The maintainer approved, thanking us for folding the six copies into one helper.
