# Make FIFO deduplication history linear in the number of messages

- **Repo:** softwaremill/elasticmq (2971★)
- **PR:** https://github.com/softwaremill/elasticmq/pull/1321
- **Type:** performance
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** https://github.com/softwaremill/elasticmq/issues/1313
- **Diff:** +27 -20 in 2 files
- **Languages:** Scala

## What

Each message sent to a FIFO queue copied the whole 5-minute deduplication history, so sends got slower as it grew. Removing outdated entries had the same problem.

## How

Keep the history in a Vector, which appends and drops from the front cheaply, and use standard collection methods instead of a custom helper.

## Impact

With 20,000 messages, adding goes from 558 ms to 3.5 ms and removing from 661 ms to 5 ms; old and new code agreed in 150,000 random steps.
