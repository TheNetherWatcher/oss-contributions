# [ISSUE #10533]🧪Cover DNS grammar boundaries in legacy NameServer targets

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10550
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10533
- **Diff:** +59 -0 in 2 files
- **Languages:** Rust

## What

DNS-name boundary cases in legacy NameServer target parsing were untested.

## How

Extends tests in name_server_target.rs for validate_dns_name/parse_legacy_namesrv_addr: 63/64-byte labels, 253/254-byte names, and invalid label forms, via the public parser.
