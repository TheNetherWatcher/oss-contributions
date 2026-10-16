# Bugfix: Copy and Save Collection used truncated parameters

- **Repo:** Velocidex/velociraptor (4425★)
- **PR:** https://github.com/Velocidex/velociraptor/pull/5085
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-16
- **Closed/merged:** 2026-10-26
- **Issue:** Velocidex/velociraptor#4981
- **Diff:** +521 -168 in 26 files
- **Languages:** Go,JavaScript,YAML

## What

Copy Collection and Save to Favorites used truncated (100-char) parameters.

## How

GUI now uses the full flow request for Copy Collection and Save Collection to Favorites, and Server.Utils.CreateCollection copy path; touches artifacts, tests and VQL docs across 26 files.
