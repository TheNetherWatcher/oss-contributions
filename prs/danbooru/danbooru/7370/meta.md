# Fix #7205: Banning or unbanning an artist edits every post during the request, inside one transaction

- **Repo:** danbooru/danbooru (2958★)
- **PR:** https://github.com/danbooru/danbooru/pull/7370
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-21
- **Closed/merged:** -
- **Issue:** danbooru/danbooru#7205
- **Diff:** +108 -6 in 5 files
- **Languages:** Ruby

## What

Banning or unbanning an artist with thousands of posts could time out and change nothing.

## How

The artist is marked right away and a background job updates the posts, stopping if the artist is unbanned or banned again.

## Impact

With 20 posts, a ban request went from 302 queries to 38, and an unban from 279 to 15. Related tests pass. Full suite not run.
