# Apply SVG skewX and skewY transforms
mikedh/trimesh · https://github.com/mikedh/trimesh/pull/2807 · bug · open · opened 2026-12-25

## What we did
SVG paths with a skewX or skewY transform loaded without the skew. Adds the two transforms to the function that turns SVG transforms into matrices.

## How we caught it
Found by comparing the supported transforms with the SVG specification; not reported before.

## Why this fix
The function already handled the other transforms, and its own documentation lists skewX as an example.

## Results
skewX(45) on a 1x1 path gives a width of 2, as the SVG specification defines.

## Outcome
Open.
