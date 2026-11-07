# fix(agent): widen NVMe unsafe_shutdowns to uint

henrygd/beszel · https://github.com/henrygd/beszel/pull/2583 · bug fix · merged · opened 2026-10-10, merged 2026-10-11

## What we did
`UnsafeShutdowns` in the NVMe SMART struct was `uint16`. A drive reporting more than 65535 unsafe shutdowns made `json.Unmarshal` fail, and the whole NVMe SMART record was dropped, leaving only `no valid SMART data found` in the agent log. We widened the field to `uint`. We also now log the unmarshal error in `parseSmartForNvme` at debug level, so a similar overflow elsewhere shows its real cause.

## How we caught it
Issue by someone else: #2582, filed by Eetezadi. Their WD Blue SN570 reported `unsafe_shutdowns: 159754`, and smartctl itself worked fine. The reporter also suggested the type change and logging the error.

## Why this fix
It is the root cause, a too-narrow integer type, and it matches the earlier fix in #2484, which widened `power_cycles` to `uint`. The extra debug log addresses the silent failure that made this hard to diagnose. We added `TestParseSmartForNvmeLargeUnsafeShutdowns`, which rewrites `unsafe_shutdowns` to 159754 in the existing `nvme0.json` fixture. It fails without the type change. We ran `go test -tags testing ./agent/ -run 'Smart|Nvme'`. We did not audit other fields for overflow, so none is claimed.

## Outcome
Merged within a day. Owner henrygd approved with "Looks good, thanks!". No measured impact beyond the regression test.
