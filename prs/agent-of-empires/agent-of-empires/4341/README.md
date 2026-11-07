# feat(docker): publish an aoe-server image per release
agent-of-empires/agent-of-empires · https://github.com/agent-of-empires/agent-of-empires/pull/4341 · feature (CI/Docker) · closed-unmerged · 2026-10-09 (closed 2026-10-12)

## What we did
We added a `publish-server-image` job to `release.yml` and a new `docker/Dockerfile.server`. On each release it pushes a multi-arch (amd64 and arm64) `ghcr.io/agent-of-empires/aoe-server` image that runs `aoe serve`. The job runs after `release`, so it sits behind the same approval. It reuses the released Linux binaries and checks their checksums instead of rebuilding. Prereleases don't get the `latest` tag.

## How we caught it
Issue #2869, filed by Seluj78 (lead of the CityHall project). CityHall operators had to build an image by hand from the release tarball.

## Why this fix
Packaging the exact binaries attached to the release means the image runs the same bytes users download, and it avoids a second Rust build. We didn't check with the issue author before opening the PR. Reviewers raised two problems:
- njbrake asked us to comment on the issue and agree the design with Seluj78 first.
- jerome-benoit requested changes. Rebuilding a historical tag such as v1.18.0 would fail, because that tag has no `docker/Dockerfile.server`. The job should skip those tags or take the Dockerfile from an immutable ref. CodeRabbit had flagged the same thing.

## Outcome
Closed without merging on 2026-10-12. The sources don't say whether the design discussion continued elsewhere.
