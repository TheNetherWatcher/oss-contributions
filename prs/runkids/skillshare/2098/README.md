# fix(audit): read each metadata file once per run
runkids/skillshare · https://github.com/runkids/skillshare/pull/2098 · performance · merged · opened 2026-12-24

## What we did
An audit read the same metadata file again for every skill. Reads each metadata file once per audit run and shares it.

## How we caught it
Open issue #2008, found while looking for performance work; reproduced locally first.

## Why this fix
Nothing is kept between runs, so results can't go stale.

## Results
800 skills: 0.72-0.77 s to 0.08-0.09 s. Identical JSON output.

## Outcome
Merged on 2026-12-25.
