# fix: stop HTTP compression settings after SET readonly = 1
ClickHouse/clickhouse-go · https://github.com/ClickHouse/clickhouse-go/pull/2151 · bug · open · opened 2026-11-21

## What we did
#2121 reads readonly once, in the server hello query. After SET readonly = 1 the driver still sent network_compression_method (and network_zstd_compression_level) with each query, so the server rejected every query when the codec or level was not the server default. After an HTTP Exec of a SET statement succeeds, the driver re-reads getSetting('readonly') in the same session without codec settings. If it is 1, or the read fails, it stops sending them and the server default codec is used. Other statements get no extra request.

## How we caught it
Taken from a bug report (#2150): LZ4/ZSTD queries over HTTP fail with code 164 (READONLY) after SET readonly = 1 in a session.

## Why this fix
This matches how a user that already has readonly = 1 at connection open is handled, and adds a request only after SET.

## Results
Test2150 runs SET readonly = 1 then queries with LZ4, ZSTD and ZSTD level 9 via clickhouse.Open and a reserved database/sql connection; on main the LZ4 and ZSTD level 9 cases fail with READONLY (26.9), with the change all pass. Test2118* still pass.

## Outcome
Open, awaiting review.
