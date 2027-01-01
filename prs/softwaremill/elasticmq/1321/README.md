# Make FIFO deduplication history linear in the number of messages
softwaremill/elasticmq · https://github.com/softwaremill/elasticmq/pull/1321 · performance · open · opened 2027-01-01

## What we did
Each message sent to a FIFO queue copied the whole 5-minute deduplication history, so sends got slower as it grew. Removing outdated entries had the same problem. Keep the history in a Vector, which appends and drops from the front cheaply, and use standard collection methods instead of a custom helper.

## How we caught it
Reported in issue #1313 with a reproduction; confirmed by timing the old and new code side by side.

## Why this fix
The issue suggested a Queue, but looking at its first element can walk the whole queue, and the cleanup does that every second. A Vector avoids this.

## Results
With 20,000 messages, adding goes from 558 ms to 3.5 ms and removing from 661 ms to 5 ms; old and new code agreed in 150,000 random steps.

## Outcome
Open.
