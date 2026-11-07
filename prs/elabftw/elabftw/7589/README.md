# elabftw: jump from a step to its link in the main text (closes #7483)
elabftw/elabftw · https://github.com/elabftw/elabftw/pull/7589 · feature · merged · opened (draft) before 2026-10-18, merged 2026-10-18

## What we did
"Copy step to cursor position" already inserts a link to the step in the main text, but you could not navigate back from the step. In view mode, a step that is linked from the main text now links to that spot. It expands the main text if collapsed, opens any enclosing accordion, scrolls the link to the middle of the screen and highlights it for 3 seconds. Steps not mentioned in the text, and experiments with hidden main text, get no link.

## How we caught it
A feature request from another user (issue #7483, NicoUBx). A collaborator suggested linking to the table of contents (#7482). We replied with the idea of using the existing step-link in the body, which became this PR.

## Why this fix
The template checks for `highlightstep=<id>#` so the link survives the steps div reload, and the trailing `#` stops step 3 matching step 13. The handler reads the rendered `#body_view`, so it works for both TinyMCE and markdown. Edit mode is not covered, because the body lives in an iframe there. We offered a follow-up. Review shaped the result: CodeRabbit noted that matching raw text could show a dead button, so we changed the check to require a real link in the rendered body (4d8f64b). The maintainer (NicolasCARPi) then turned the button into a plain link because the button was too big. We added a Cypress test, but the PR was opened as a draft because the full stack could not run locally, so that test was unverified at opening time.

## Outcome
Merged on 2026-10-18 after approval from NicolasCARPi.
