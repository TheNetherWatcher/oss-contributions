# Fix #7205: Banning or unbanning an artist edits every post during the request, inside one transaction
danbooru/danbooru · https://github.com/danbooru/danbooru/pull/7370 · bug · open · opened 2026-12-21

## What we did
Banning or unbanning an artist with thousands of posts could time out and change nothing. The artist is marked right away and a background job updates the posts, stopping if the artist is unbanned or banned again.

## How we caught it
Open issue in the tracker.

## Why this fix
The slow part leaves the web request and its transaction, and a quick unban cannot leave posts banned.

## Results
With 20 posts, a ban request went from 302 queries to 38, and an unban from 279 to 15. Related tests pass. Full suite not run.

## Outcome
Open, awaiting review.
