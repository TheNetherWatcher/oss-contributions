# fix(web): address MCP servers in their own namespace

- **Repo:** sympozium-ai/sympozium (674★)
- **PR:** https://github.com/sympozium-ai/sympozium/pull/696
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-30
- **Closed/merged:** 2026-11-03
- **Issue:** sympozium-ai/sympozium#329
- **Diff:** +157 -32 in 6 files
- **Languages:** TypeScript

## What

Web UI per-server MCP calls (delete, suspend, token, detail) used the selected namespace, so servers in other namespaces returned 'mcpserver not found'.

## How

api.mcpServers get/delete/patch/authStatus/authToken take an optional namespace sent as ?namespace= with skipNamespace; hooks, query keys and pages pass it; Cypress test added.
