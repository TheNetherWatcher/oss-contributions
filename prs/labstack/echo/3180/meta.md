# fix(ip): strip IPv6 zone before parsing IPs in ExtractIPFromXFFHeader

- **Repo:** labstack/echo (32790★)
- **PR:** https://github.com/labstack/echo/pull/3180
- **Type:** bug
- **Status:** closed-unmerged
- **Opened:** 2026-10-16
- **Closed/merged:** 2026-11-12
- **Issue:** labstack/echo#3179
- **Diff:** +63 -5 in 3 files
- **Languages:** Go

## What

ExtractIPFromXFFHeader failed for link-local peers with IPv6 zone (fe80::1%eth0) and returned proxy IP instead of client IP.

## How

Adds stripIPv6Zone used before net.ParseIP in the XFF loop and reuses it in isTrustedPeer; tests added.
