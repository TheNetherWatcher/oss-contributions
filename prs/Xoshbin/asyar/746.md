# feat(agents): add Copy Last Response action to the chat ⌘K palette

- **Repo:** Xoshbin/asyar (979★)
- **PR:** https://github.com/Xoshbin/asyar/pull/746
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-13
- **Issue:** Xoshbin/asyar#744
- **Diff:** +310 -1 in 9 files
- **Languages:** TypeScript, Svelte

## What

Adds a 'Copy Last Response' action to the agent chat command palette (⌘K).

## How

New agents:copy-last-response action; agentsManager.lastAssistantMessageText mirrors latest assistant message (set in AgentChatView's load effect) so the action gates visibility and copies synchronously; helpers and tests added.
