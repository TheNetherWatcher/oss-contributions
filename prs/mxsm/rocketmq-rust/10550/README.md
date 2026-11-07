# [ISSUE #10533] Cover DNS grammar boundaries in legacy NameServer targets
mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10550 · tests · merged · 2026-09-12

## What we did
We extended the `tests` module in `name_server_target.rs` with four boundary tests for `validate_dns_name` and `parse_legacy_namesrv_addr`. They check that:
- A 63-byte label is accepted and a 64-byte label is rejected.
- A 253-byte total name is accepted and a 254-byte name is rejected, with each label inside the 63-byte limit.
- Empty labels and labels starting or ending in `-` are rejected, while interior hyphens and underscores are accepted.
- Mixed-case and trailing-dot variants normalize and deduplicate to the first entry, without reordering the other target.

We also added a CHANGELOG entry. No parsing logic changed.

## How we caught it
The maintainer (mxsm) filed issue #10533. It noted that the parser tests covered common IPv4, IPv6 and DNS forms but had no explicit boundary cases for length limits, hyphen rules, or normalize-before-dedupe.

## Why this fix
The task was test coverage. The tests call the public parser instead of copying its checks, so they track real behavior. For the 253/254 case, labels stay within 63 bytes so the total-length rule is what trips, not the label rule. The tests are deterministic and use only string inputs. Review feedback did not change the design.

## Outcome
Approved and merged by mxsm on 2026-09-12, about an hour after opening. The PR body reports the module tests and `cargo fmt --check` passed.
