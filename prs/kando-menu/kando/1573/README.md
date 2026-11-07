# :tada: Add "Send TCP Message" action
kando-menu/kando · https://github.com/kando-menu/kando/pull/1573 · feature · merged 2026-10-25 (opened 2026-10-09)

## What we did
Added a new "Send TCP Message" action, modelled on the existing Send WebSocket Message action. Users configure host (default 127.0.0.1), port (default 23), a multiline message and an optional "Append Line Break" (CRLF). The main process opens a connection with Node's `net` module, writes the message and half-closes the socket. Connection errors and a 5 second timeout reject the action so failures appear in the usual "Failed to execute workflow" notification. It touched the settings schema, action registry, executor, a settings UI component, English strings, the changelog, and added unit tests against a local TCP server.

## How we caught it
Feature request from another user: issue #1572 (Luctarie) asked for a raw TCP action because an app speaks Telnet and they were using a PowerShell workaround. We commented with the plan before coding.

## Why this fix
Mirroring the WebSocket action keeps the implementation, error handling and UI consistent with existing code. The CRLF option exists because Telnet-style line protocols usually expect it, and it defaults to off. Half-closing after the write signals end of message without needing a protocol. Not recorded: alternatives considered beyond this; from the issue, the only other path was shelling out. Local checks: prettier, lint, tscheck, tests (78 passing) and `reuse lint`.

## Outcome
Approved by maintainer Schneegans, who held it until after a 3.0.1 bug-fix release and merged it as a 3.1.0 feature.
