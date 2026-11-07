# AI SPAM
refined-github/refined-github · https://github.com/refined-github/refined-github/pull/10082 · bug fix · closed (unmerged) · 2026-09-12

## What we did
We fixed `mark-pinned`, which had stopped marking pinned issues in the issue list. The selector matched the pinned link with an exact `href` equal to the DOM-resolved absolute URL. We changed it to an ends-with match on the link's `pathname`, so it works for relative and absolute hrefs. The diff is 2 lines in `mark-pinned.tsx`.

## How we caught it
Issue #10081, filed by maintainer fregante, asked whether `mark-pinned` was broken. It was reported on Safari with a screenshot. We inspected the live issues page and found the pinned list now renders relative hrefs.

## Why this fix
The root cause was the exact-match selector against an absolute URL, not the feature itself. Matching on `pathname` covers both forms. We did not test other approaches; none are recorded. In a PR comment we said we had built the extension, loaded it into Chromium and compared before and after. The pin icon element was missing before and present after.

## Outcome
Closed without merging. The PR was titled "AI SPAM", and a bot closed it as a suspected AI-generated PR that lacked a screenshot or video. We then added before and after images and offered a video, but fregante replied that without a screenshot he would not reopen it and did not want to read AI-generated comments. It stayed closed.
