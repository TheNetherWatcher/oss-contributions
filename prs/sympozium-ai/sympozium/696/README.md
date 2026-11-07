# fix(web): address MCP servers in their own namespace
sympozium-ai/sympozium · https://github.com/sympozium-ai/sympozium/pull/696 · bug fix (web client) · merged · opened 2026-10-30, merged 2026-11-03

## What we did
The MCP Servers list shows servers from every namespace, but the web client's per-server calls (get, delete, patch, auth status, token save) used the namespace selector, so servers in `sympozium-system` were looked up in `default` and failed with "mcpserver not found". The API client methods now take an optional namespace and send it explicitly. The hooks pass it through, query keys include it, and the page actions and the detail link use each row's own namespace. A new stubbed Cypress spec checks that delete, suspend, token save and the detail page all request `namespace=sympozium-system`.

## How we caught it
Issue #329, filed by another user and later confirmed by a maintainer with live-cluster checks: servers existed only in `sympozium-system`. A maintainer's status comment pointed at the `apiFetch` calls in `api.ts` as the cause.

## Why this fix
It fixes the root cause (wrong namespace source) across the whole path, not just delete. No Go changes were needed because the API already honours `?namespace=`. Without a namespace the methods fall back to the selector, so other callers behave as before. We did not address the `TOOLS = 0` symptom from the issue, and the maintainer agreed to keep it separate. Cypress passed locally against vite and `tsc -b` was clean; not tried against a live cluster.

## Outcome
Approved by maintainer AlexsJones on 2026-10-30 (he noted the fix covered the whole path) and merged 2026-11-03.
