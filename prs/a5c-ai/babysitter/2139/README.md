# fix(sdk): session:associate --force updates run_dir with run_id
a5c-ai/babysitter · https://github.com/a5c-ai/babysitter/pull/2139 · bug · open · opened 2027-01-01

## What we did
Moving a session to a new run kept the old run folder, so the stop hook kept driving the finished run and writing to its journal. Save the run id and folder together, and ignore a stored folder that belongs to another run.

## How we caught it
Filed issue, accepted by a maintainer.

## Why this fix
The extra check in the hook covers session files that already have the wrong pair, as a maintainer asked.

## Results
4 new test cases fail on the old code and pass now.

## Outcome
Open.
