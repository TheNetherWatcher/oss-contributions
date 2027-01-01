# Make Coreness run in linear time
jgrapht/jgrapht · https://github.com/jgrapht/jgrapht/pull/1454 · performance · open · opened 2027-01-01

## What we did
Scoring vertices by coreness took quadratic time on large graphs, because taking the first item of a mostly emptied hash set scans all its empty slots. Keep the buckets in linked hash sets, which find their first item in constant time. Added a test comparing random graphs with the definition.

## How we caught it
Read the source looking for hidden quadratic loops, then timed it at doubling sizes: each doubling took about four times as long.

## Why this fix
The class documentation cites a linear-time method, and changing the set type is enough to reach it without touching the algorithm.

## Results
On 128,000 vertices a random tree goes from 8.2 s to 0.06 s and a sparse graph from 2.7 s to 0.11 s; scores were the same on 2,000 random graphs.

## Outcome
Open.
