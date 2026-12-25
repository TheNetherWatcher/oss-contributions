# feat(rays): aim at the center of an offset stop aperture

- **Repo:** optiland/optiland (1180★)
- **PR:** https://github.com/optiland/optiland/pull/1479
- **Type:** feature
- **Status:** closed-unmerged
- **Opened:** 2026-12-24
- **Closed/merged:** 2026-12-24
- **Issue:** #940
- **Diff:** +278 -10 in 8 files
- **Languages:** Python

## What

Ray aiming centered the rays on the stop surface even when the stop had an offset aperture, so part of the opening got no rays.

## How

Adds aim_at_aperture_center=True for the iterative and robust modes; paraxial aiming raises a clear error.

## Impact

Rays fill the offset aperture; same OPD as moving the whole stop. Tests run on NumPy and PyTorch.
