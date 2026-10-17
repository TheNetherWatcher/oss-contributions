# docs: note on_connect must be called before bind

- **Repo:** actix/actix-web (24924★)
- **PR:** https://github.com/actix/actix-web/pull/4341
- **Type:** docs
- **Status:** merged
- **Opened:** 2026-10-17
- **Closed/merged:** 2026-10-17
- **Issue:** actix/actix-web#3684
- **Diff:** +6 -0 in 2 files
- **Languages:** Rust

## What

on_connect silently does nothing if called after bind().

## How

Adds a 'Call Order' doc section to on_connect in server.rs and changelog entry.
