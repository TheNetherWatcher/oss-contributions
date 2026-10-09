# feat(docker): publish an aoe-server image per release

- **Repo:** agent-of-empires/agent-of-empires (3665★)
- **PR:** https://github.com/agent-of-empires/agent-of-empires/pull/4341
- **Type:** ci-build
- **Status:** closed-unmerged
- **Opened:** 2026-10-09
- **Closed/merged:** 2026-10-12
- **Issue:** agent-of-empires/agent-of-empires#2869
- **Diff:** +130 -1 in 4 files
- **Languages:** YAML,Dockerfile,Markdown

## What

Publish a aoe-server container image on each release so users can pull rather than build. PR closed without merging.

## How

Adds publish-server-image job to release.yml building ghcr.io/agent-of-empires/aoe-server for amd64/arm64 from release artifacts (sha256-verified, no Rust rebuild), plus Dockerfile.server and docs.
