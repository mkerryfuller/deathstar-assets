# deathstar-assets

Runtime 3D assets for the Death Star Battle game (https://deathstar.mkf46.workers.dev),
loaded by the game page from this repo via CDN. Private friends-only game.

Ship models (GLB, optimized with glTF-Transform: prune/dedup/weld/simplify/quantize):
- xwing.glb, bwing.glb, tie.glb, tiebomber.glb — from sandman45/TieFighter (GitHub, Unlicense),
  webGL/models fleet. Native 512px PBR textures kept.

Station surface maps (WebP, from trer2001/ds1-orbit, GitHub):
- ds-hull.webp — 8192x4096 surface luminance map (that project's surface is generated
  from photographs of the studio model)
- ds-lights.webp — 8192x4096 window-lights map (emissive)
- ds-detail.webp — 2048x2048 tiling normal-detail map
