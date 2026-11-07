# fix broken emoji-key links in readme

processing/p5.js · https://github.com/processing/p5.js/pull/9140 · docs fix · merged · 2026-09-07 (opened 2026-09-05)

## What we did
We changed one line in the README's Contributors section. Two links to the all-contributors emoji key pointed at the old repository path and returned 404. We pointed both at the current docs page, https://allcontributors.org/en/reference/emoji-key/.

## How we caught it
Another contributor (amy-b) filed issue #9097 with the steps to reproduce: open the README, scroll to Contributors, click the two links. We commented that we would take it. The PR description says we checked the HTTP status and redirect chain of the old links and confirmed the new target worked. The all-contributors project had moved from `all-contributors/all-contributors` to `all-contributors/allcontributors.org`.

## Why this fix
Updating the link targets fixes the root cause, the moved docs. The issue itself proposed the exact replacement URL, so there was nothing to design. We left the "all-contributors specification" link alone because it still resolves. No code, reference or tests were affected, so only lint was relevant and it passed.

## Outcome
Merged on 2026-09-07 by maintainer ksen0 after one approval (skyyash). No change requests. The PR changed 1 line (+1/-1).
