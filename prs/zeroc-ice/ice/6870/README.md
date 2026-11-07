# Remove dead property names from PropertyNames.xml
zeroc-ice/ice · https://github.com/zeroc-ice/ice/pull/6870 · cleanup (dead config) · merged · opened 2026-10-17, merged 2026-11-04

## What we did
We removed property names that were accepted by validation but that no code reads: `IceStorm.TopicManager.Proxy` and `IceGrid.Registry.Trace.Subscriber`, `.Topic` and `.TopicManager`. `PropertyNames.cpp` was regenerated with `makeprops.py`. These properties are C++ only, so no other language changed. We also added a changelog fragment.

## How we caught it
This is part of issue #6741, filed by a maintainer (pepone). It came from reviewing the property reference docs. The issue shows a `git grep` finding no readers for these names. The PR is labelled "part of" because the issue's other items need a maintainer decision.

## Why this fix
Leaving dead names in place means `setProperty` accepts them and silently ignores them, which defeats the validation and misleads the docs. We left out `IceGridAdmin.Discovery.*` and the `.Data` read in `PlatformInfo.cpp` on purpose, since the issue says those need a decision on whether to restore or remove.

Verification was limited. The generated file compiled with `clang++ -fsyntax-only`, and we did not run the full build or test suite. The review asked for a changelog fragment. A 3.9.0 registry configured with a removed trace property will now fail to start with an unknown-property error, and the replacement `IceStorm.Trace.*` properties are not documented elsewhere. We added the suggested entry.

## Outcome
Merged on 2026-11-04. One CI job, `android-bt`, failed on an emulator boot timeout before any test ran. We flagged it as a flake, and a maintainer re-ran it and agreed it was unrelated.
