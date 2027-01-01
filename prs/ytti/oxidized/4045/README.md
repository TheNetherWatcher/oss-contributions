# ssh: fix timeouts with large configurations
ytti/oxidized · https://github.com/ytti/oxidized/pull/4045 · performance · open · opened 2027-01-01

## What we did
Backups of configurations of a few MB timed out over SSH, because the reader slept 0.1 s before each prompt check while data arrives 8 KB at a time, and searched the whole output again after every read. Skip the sleep while an SSH packet is only partly received, and continue each search where the last one stopped, going back 4 KB. When a model has changed the output, all of it is searched again.

## How we caught it
Issue #4040 suspected the repeated searches. Timing a real SSH session showed that most of the time was spent sleeping.

## Why this fix
Keeping the sleep when no data is on its way leaves slow devices as they were, and searching again from the start after a change keeps the models working as before.

## Results
Fetching 3 MB from a local OpenSSH server goes from 26 s to 0.5 s with the same output; replaying the recorded sessions of 43 models gave the same results as before.

## Outcome
Open.
