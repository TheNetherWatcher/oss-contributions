# [querydb] Match Runtime.exec calls in the Java call-to-exec query
joernio/joern · https://github.com/joernio/joern/pull/6697 · bug · open · opened 2026-12-25

## What we did
The query for calls to Runtime.exec in Java code never found anything. Selects the method by its full name instead of its short name.

## How we caught it
Issue #6695.

## Why this fix
The other Java queries already select methods by full name.

## Results
Calls to all overloads of Runtime.exec are reported.

## Outcome
Open.
