# [fix] [#595] Stream lazy seq response bodies

- **Repo:** http-kit/http-kit (2568★)
- **PR:** https://github.com/http-kit/http-kit/pull/623
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-19
- **Closed/merged:** -
- **Issue:** http-kit/http-kit#595
- **Diff:** +85 -1 in 3 files
- **Languages:** Java, Clojure

## What

A Ring handler returning a lazy seq body (e.g. SSE) hung: http-kit realized and buffered the whole seq before sending anything.

## How

Non-Counted seq bodies are sent element by element on the worker thread through the existing AsyncChannel send/serverClose path (chunked on 1.1, close-delimited on 1.0). First element realized before headers so errors still 500; later errors abort without the final chunk. Counted seqs and HEAD keep the buffered path.

## Impact

New test-lazy-seq-body-streams (event 1 before event 2, keep-alive, empty, HTTP/1.0, error mid-seq) fails without fix. rake 148 tests and rake test_java 83 tests pass.
