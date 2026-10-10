# fix(shapes): Default Stretch to Fill for Ellipse/Rectangle subclasses

- **Repo:** unoplatform/uno (10106★)
- **PR:** https://github.com/unoplatform/uno/pull/25188
- **Type:** bug
- **Status:** open
- **Opened:** 2026-10-10
- **Closed/merged:** -
- **Issue:** unoplatform/uno#24978
- **Diff:** +90 -2 in 5 files
- **Languages:** C#

## What

Classes deriving from Ellipse/Rectangle defaulted Stretch to None and rendered nothing.

## How

Shape.StretchProperty default handling changed so subclasses default to Stretch.Fill (touches Shape.cs and DependencyProperty.cs); runtime and unit tests added.
