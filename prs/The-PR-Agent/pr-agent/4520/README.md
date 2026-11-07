# fix(providers): validate suggestion line ranges in Gerrit, Gitea and CodeCommit
The-PR-Agent/pr-agent · https://github.com/The-PR-Agent/pr-agent/pull/4520 · bug fix + tests · merged · opened 2026-10-30, merged 2026-10-31

## What we did
The shared `_is_valid_code_suggestion` now rejects any start line below 1. Before, it accepted negative starts other than -1. Gerrit, Gitea and CodeCommit now run it before publishing, so they skip inverted ranges and bad starts as GitHub and Bitbucket already did. Local and plain-diff providers only render the range to markdown, so we left them alone.

## How we caught it
Issue #4514, filed by someone else (IsmaelMartinez). It listed five provider overrides with no range check.

## Why this fix
Gerrit is where it does real damage. `add_suggestion` writes `lines[:start-1]`, the suggestion, then `lines[end:]`, so a 5-to-3 range repeats line 4. Gitea and CodeCommit anchor on the start line only, so they just skip malformed input. The validator reads both keys with `.get()` so those two still accept suggestions with no end line. Tests cover the validator, Gerrit leaving the file untouched, Gitea skipping bad suggestions while posting a valid one, and CodeCommit not publishing an inverted range. 15,629 unit tests passed, and no live provider run was done. Review feedback shaped two changes. The maintainer asked Gerrit to skip a missing or `None` end line, since it would otherwise still rewrite the file. We also adopted the review bot's suggestion to reject non-int line numbers (strings, floats, booleans).

## Outcome
Merged 2026-10-31 after IsmaelMartinez approved.
