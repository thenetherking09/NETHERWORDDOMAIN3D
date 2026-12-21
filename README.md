# Netherworld Castle — 3D Environment Studio

This repository owns the standalone 3D asset and rendering pipeline for Netherworld Castle. The production website is intentionally separate and uses lightweight static 2D Gothic room artwork for navigation and compatibility with low-powered devices.

## Contents

- `src/Scene3D.tsx` and `src/RoomSceneCanvas.tsx`: archived interactive Three.js room implementation retained for future reference and migration.
- `src/environment-assets.ts`: environment asset registry.
- `scripts/blender/`: Blender scene construction and preview rendering.
- `scripts/acquire_polyhaven_asset.py`: open-asset acquisition helper.
- `.github/workflows/acquire-castle-assets.yml`: automated asset acquisition workflow.
- `docs/`: art pipeline and asset/source register.

## Direction

Build realistic, cinematic Gothic castle environments only. The castle is the entire world: no village, wilderness, shrine expedition, combat, loot, merchant economy, or RPG mission environments.

The main website must not depend on a live WebGL scene. Deliver optimized pre-rendered stills / image sequences for the website, with interactive HTML/CSS doorway navigation and accessible reduced-motion behavior.

## Blender

Run scripts with Blender's bundled Python:

```bash
blender --background --python scripts/blender/create_grand_hall.py
blender --background --python scripts/blender/render_asset_preview.py -- --output /tmp/netherworld-preview.png
```

Check each asset's source and licence in `docs/open-environment-asset-register.md` before redistribution. Never assume a downloaded model is suitable for a particular room: the Poly Haven Modular Fort asset is an exterior/gate modular study, not a Grand Hall interior.

## Website integration contract

Export optimized WebP/AVIF stills at multiple responsive widths, with a text/gradient fallback. The main app owns permissions, routes, data, and navigation. This repository owns only 3D authoring, model source files, and render outputs.
