# Make Coreness run in linear time

- **Repo:** jgrapht/jgrapht (2785★)
- **PR:** https://github.com/jgrapht/jgrapht/pull/1454
- **Type:** performance
- **Status:** open
- **Opened:** 2027-01-01
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +50 -2 in 2 files
- **Languages:** Java

## What

Scoring vertices by coreness took quadratic time on large graphs, because taking the first item of a mostly emptied hash set scans all its empty slots.

## How

Keep the buckets in linked hash sets, which find their first item in constant time. Added a test comparing random graphs with the definition.

## Impact

On 128,000 vertices a random tree goes from 8.2 s to 0.06 s and a sparse graph from 2.7 s to 0.11 s; scores were the same on 2,000 random graphs.
