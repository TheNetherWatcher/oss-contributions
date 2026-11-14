# Defer layers control list rebuild while collapsed

- **Repo:** Leaflet/Leaflet (45924★)
- **PR:** https://github.com/Leaflet/Leaflet/pull/10585
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-14
- **Closed/merged:** 2026-11-14
- **Issue:** #10266
- **Diff:** +169 -11 in 2 files
- **Languages:** JavaScript

## What

Adding layers one by one to LayersControl rebuilt the whole list each time, and every rebuild also ran _checkDisabledLayers per item, so adding n layers was quadratic (25 s for 2000 overlays on a collapsed control).

## How

_checkDisabledLayers runs once per _update; while the control is collapsed (list hidden) addOverlay/addBaseLayer only mark the list stale and expand() rebuilds it once before measuring height. Expanded controls, removeLayer and map events still update synchronously.

## Impact

Collapsed: 2000 overlays 25.2 s -> 0.3 ms + 13 ms on expand; collapsed:false 2000 overlays >30 s -> 14.5 s.
