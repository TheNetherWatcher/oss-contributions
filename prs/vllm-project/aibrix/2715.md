# [Misc] Use explicit Area field as primary source for area/* labels

- **Repo:** vllm-project/aibrix (5182★)
- **PR:** https://github.com/vllm-project/aibrix/pull/2715
- **Type:** ci-build
- **Status:** closed-unmerged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-30
- **Issue:** vllm-project/aibrix#2714
- **Diff:** +178 -8 in 5 files
- **Languages:** Python, YAML

## What

Issue/PR bot applied area labels by keyword matching over the whole body, tagging unrelated areas.

## How

Adds an Area dropdown to issue forms and an Area checklist to the PR template; aibrix-bot.py uses it first, keyword match only as fallback (max one label); fixes stale default labels; extends --self-test.
