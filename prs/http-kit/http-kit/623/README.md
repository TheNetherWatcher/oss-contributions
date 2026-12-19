# [fix] [#595] Stream lazy seq response bodies
http-kit/http-kit · https://github.com/http-kit/http-kit/pull/623 · bug · open · opened 2026-12-19

## What we did
A Ring handler returning a lazy seq body (e.g. SSE) hung: http-kit realized and buffered the whole seq before sending anything. Non-Counted seq bodies are sent element by element on the worker thread through the existing AsyncChannel send/serverClose path (chunked on 1.1, close-delimited on 1.0). First element realized before headers so errors still 500; later errors abort without the final chunk. Counted seqs and HEAD keep the buffered path.

## How we caught it
Found via contribution search: maintainer-confirmed bug labelled 'pr welcome' with a concrete done-check.

## Why this fix
Reuses the existing async write path instead of adding a new one; doesn't block the #587 StreamableResponseBody work.

## Results
New test-lazy-seq-body-streams (event 1 before event 2, keep-alive, empty, HTTP/1.0, error mid-seq) fails without fix. rake 148 tests and rake test_java 83 tests pass.

## Outcome
Open, awaiting review.
