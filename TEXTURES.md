# Emergence — photographic texture sources

Added Dec 22, 2026 (photographic texture pass for the 3D view).
Every texture below is a real photograph from a CC0 source. No
generated imagery. Each source's own license page was read and
verified on Dec 22, 2026:

- ambientCG — "All ambientCG assets are provided under the
  Creative Commons CC0 1.0 Universal License."
  https://docs.ambientcg.com/license/
- Poly Haven — "Our assets are all licensed as CC0, which is
  effectively Public Domain."
  https://polyhaven.com/license

CC0 means the raw files may be included in the project, modified,
and redistributed, commercially or not, with no attribution
required. They are credited here anyway, as a record.

## What ships, and where it came from

| In-game material | Source asset | Author / source | License | Page |
|---|---|---|---|---|
| Grass ground | Grass001 (1K Color) | ambientCG | CC0 1.0 | https://ambientcg.com/a/Grass001 |
| Dry dirt / scrub ground | Ground003 (1K Color) | ambientCG | CC0 1.0 | https://ambientcg.com/a/Ground003 |
| Rock face | Rock030 (1K Color) | ambientCG | CC0 1.0 | https://ambientcg.com/a/Rock030 |
| Snow | Snow004 (1K Color) | ambientCG | CC0 1.0 | https://ambientcg.com/a/Snow004 |
| Sand | Aerial Beach 01 (1K Diffuse) | Rob Tuytel / Poly Haven | CC0 | https://polyhaven.com/a/aerial_beach_01 |
| Tree canopy | Forest Leaves 03 (1K Diffuse) | Poly Haven | CC0 | https://polyhaven.com/a/forest_leaves_03 |
| Tree trunks (bark) | Bark Brown 02 (1K Diffuse) | Poly Haven | CC0 | https://polyhaven.com/a/bark_brown_02 |

## Processing applied (all of it recorded, none of it hidden)

- Downscaled: grass, dirt, rock, canopy to 1024x1024; sand, snow,
  bark to 512x512.
- Wrap fix: each map was blended with its own half-offset roll
  across the outer band so opposite edges meet continuously
  (measured seam discontinuity is at the level of the image's own
  interior pixel noise — no visible seam line).
- Canopy colour grade: Forest Leaves 03 is a dry-season leaf
  photograph with a brown cast. It was graded toward living green
  (red x0.78, green x1.22, blue x0.80, blended 70/30 with the
  original) so crowns read as living canopy, then given a
  brightness lift (gamma 0.72, gain 1.12) because the source is
  deep-shade foliage that rendered near-black at crown scale
  (mean RGB 57/61/27 before, 96/99/53 after). The leaf detail is
  the photograph's own; only colour balance and brightness were
  shifted.
- Encoded as JPEG quality 82 and embedded base64 in textures.js
  (the push pipeline carries text only). Total textures.js is
  ~1.7 MB.
- Normal maps are NOT shipped. They are derived at runtime from
  each colour map's luminance (Sobel) in index.html, so no second
  set of images is carried.
