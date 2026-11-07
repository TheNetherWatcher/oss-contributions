# Fix portal "element was not added to the document in time" error
refined-github · https://github.com/refined-github/refined-github/pull/10083 · bug fix · closed, unmerged · 2026-09-12

## What we did
We changed the `portal` Svelte action (used by `tool-tip`) in `source/helpers/portal.ts`. If the node isn't connected when the queued microtask runs, it now waits one animation frame before throwing. Because `move()` became async, we added a `destroyed` guard so an unmounted action does nothing.

## How we caught it
Not self-sourced. User jaidan22 filed #10071 with the stack trace and a repro URL (dotnet/efcore issue 12088). Maintainer fregante said he had seen the error for a while. He later found it comes from `status-subscription`, with no obvious delay in the feature, and noted it fails even with `requestAnimationFrame` while the portal still ends up working.

## Why this fix
Some features attach the tooltip's host element asynchronously, so a disconnected node right after the microtask is legitimate. One extra frame covers that, and a node that never connects still throws, so real bugs are not hidden. The race can't be reproduced on demand in a real page. We posted a deterministic repro with a fake node whose connection flips on a timer. On `main` it threw the reported error. On the branch, an async insert succeeded, a never-connecting node still threw, and a destroyed action was a clean no-op. Fregante's remark that `requestAnimationFrame` alone may not be enough is a risk to this approach.

## Outcome
Auto-closed by a bot within minutes as a suspected AI-generated PR, which asked for a screenshot or video before it would reopen. We replied with the repro above. No maintainer response or reopening is recorded.
