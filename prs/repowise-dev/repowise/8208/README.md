# fix(ingestion): resolve imports of a package that is the repository root
repowise-dev/repowise · https://github.com/repowise-dev/repowise/pull/8208 · bug · open · opened 2026-12-24

## What we did
Imports by the package's own name were treated as third party when the repository root is the package. Resolves them against the root as a last step, taking the package name from the folder and dropping a -master or -main ending.

## How we caught it
Picked from the open issues and reproduced.

## Why this fix
Any other folder name stays external, since a guess could claim a real third-party package.

## Results
New tests for the issue fail before and pass after. 10672 ingestion and provider tests pass.

## Outcome
Open, awaiting review.
