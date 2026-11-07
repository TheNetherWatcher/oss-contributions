# deps: remove unused vertex-sdk, cheerio and @types/minimatch
GoogleChrome/modern-web-guidance-src · https://github.com/GoogleChrome/modern-web-guidance-src/pull/2098 · dependency cleanup · merged · 2026-10-17

## What we did
We removed three unused dependencies from `package.json` and updated `pnpm-lock.yaml`: `@anthropic-ai/vertex-sdk`, `cheerio` and `@types/minimatch`. The lockfile also drops their transitive packages, which is most of the 201 deleted lines.

## How we caught it
A maintainer-filed issue (#2092, by Rick Viscomi) listed several unused packages. We took part of that list and checked each item against the repo before changing anything.

## Why this fix
For each package we checked for references. `vertex-sdk` had none. `cheerio` had no imports, and its only text match was in a generated patch file. `@types/minimatch` is redundant because `minimatch` ^10 ships its own types. We left out two items from the issue. `colors` is still needed, since `src/harness/backfill.ts` and `evaluate.ts` do `import 'colors'` for its String prototype extensions, so the issue's claim that it is unused looked wrong. `@google/gemini-cli-core` needs its type import moved to a local `.d.ts` first, so we left that for a separate change. We ran `pnpm install --frozen-lockfile`, `pnpm typecheck` and `pnpm lint`, and all passed. `pnpm test` had 5 failures (date-dependent and pipeline-report tests) that fail the same way on main without the change.

## Outcome
Merged the same day by a maintainer (paulirish approved). The Google CLA check initially flagged the PR; the PR body notes it still needed signing.
