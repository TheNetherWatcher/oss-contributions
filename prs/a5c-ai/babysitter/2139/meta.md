# fix(sdk): session:associate --force updates run_dir with run_id

- **Repo:** a5c-ai/babysitter (1983★)
- **PR:** https://github.com/a5c-ai/babysitter/pull/2139
- **Type:** bug
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** #2127
- **Diff:** +96 -3 in 5 files
- **Languages:** TypeScript

## What

Moving a session to a new run kept the old run folder, so the stop hook kept driving the finished run and writing to its journal.

## How

Save the run id and folder together, and ignore a stored folder that belongs to another run.

## Impact

4 new test cases fail on the old code and pass now.
