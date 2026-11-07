# 🎉 Add "Send TCP Message" action

- **Repo:** kando-menu/kando (6601★)
- **PR:** https://github.com/kando-menu/kando/pull/1573
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-10-09
- **Closed/merged:** 2026-10-25
- **Issue:** kando-menu/kando#1572
- **Diff:** +344 -0 in 12 files
- **Languages:** TypeScript

## What

New menu action that sends a message over plain TCP (host, port, message, optional CRLF), useful for Telnet-style apps.

## How

Modelled on Send WebSocket Message: new send-tcp-message schema type, registry entry, main-process executor using Node net (5s timeout, half-close), settings UI component and English strings.
