# fix(agent): widen NVMe unsafe_shutdowns to uint

- **Repo:** henrygd/beszel (26881★)
- **PR:** https://github.com/henrygd/beszel/pull/2583
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-11
- **Issue:** henrygd/beszel#2582
- **Diff:** +26 -1 in 3 files
- **Languages:** Go

## What

NVMe SMART data vanished for drives with over 65535 unsafe shutdowns because uint16 overflowed JSON unmarshal.

## How

Widened UnsafeShutdowns from uint16 to uint (as done for power_cycles) and log the unmarshal error at debug level; test with 159754 value.
