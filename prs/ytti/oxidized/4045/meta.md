# ssh: fix timeouts with large configurations

- **Repo:** ytti/oxidized (3733★)
- **PR:** https://github.com/ytti/oxidized/pull/4045
- **Type:** performance
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** #4040
- **Diff:** +115 -6 in 5 files
- **Languages:** Ruby

## What

Backups of configurations of a few MB timed out over SSH, because the reader slept 0.1 s before each prompt check while data arrives 8 KB at a time, and searched the whole output again after every read.

## How

Skip the sleep while an SSH packet is only partly received, and continue each search where the last one stopped, going back 4 KB. When a model has changed the output, all of it is searched again.

## Impact

Fetching 3 MB from a local OpenSSH server goes from 26 s to 0.5 s with the same output; replaying the recorded sessions of 43 models gave the same results as before.
