# Apply SVG skewX and skewY transforms

- **Repo:** mikedh/trimesh (3793★)
- **PR:** https://github.com/mikedh/trimesh/pull/2807
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +12 -0 in 2 files
- **Languages:** Python

## What

SVG paths with a skewX or skewY transform loaded without the skew.

## How

Adds the two transforms to the function that turns SVG transforms into matrices.

## Impact

skewX(45) on a 1x1 path gives a width of 2, as the SVG specification defines.
