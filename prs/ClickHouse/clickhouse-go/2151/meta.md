# fix: stop HTTP compression settings after SET readonly = 1

- **Repo:** ClickHouse/clickhouse-go (3357★)
- **PR:** https://github.com/ClickHouse/clickhouse-go/pull/2151
- **Type:** bug
- **Status:** open
- **Opened:** 2026-11-21
- **Closed/merged:** -
- **Issue:** ClickHouse/clickhouse-go#2150
- **Diff:** +211 -1 in 3 files
- **Languages:** Go

## What

#2121 reads readonly once, in the server hello query. After SET readonly = 1 the driver still sent network_compression_method (and network_zstd_compression_level) with each query, so the server rejected every query when the codec or level was not the server default.

## How

After an HTTP Exec of a SET statement succeeds, the driver re-reads getSetting('readonly') in the same session without codec settings. If it is 1, or the read fails, it stops sending them and the server default codec is used. Other statements get no extra request.

## Impact

Test2150 runs SET readonly = 1 then queries with LZ4, ZSTD and ZSTD level 9 via clickhouse.Open and a reserved database/sql connection; on main the LZ4 and ZSTD level 9 cases fail with READONLY (26.9), with the change all pass. Test2118* still pass.
