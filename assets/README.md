# assets/ — composited pot & plant renders (from Figma)

Real renders pulled from Figma file `KLRJyy5g05eK4RgZ99zlqy`, page/section
`196:31`, exported at 2× and optimized to WebP (all < 60KB, target < 150KB).

## Files
| file | variant | Figma node |
|---|---|---|
| `pot-1.webp` | Matte white | 196:28 |
| `pot-2.webp` | Sage | 196:15 |
| `pot-3.webp` | Terracotta | 196:14 |
| `pot-4.webp` | Charcoal | 196:13 |
| `plant-1.webp` | Ficus | 196:12 |
| `plant-2.webp` | Fern | 196:9 |
| `plant-3.webp` | Basil | 196:10 |
| `plant-4.webp` | Succulent | 196:26 |
| `plant-5.webp` | Pilea | 196:11 |
| `plant-6.webp` | Monstera | 196:7 |

All are 792×792 (396 @2×). **Pots are opaque** (they keep the studio backdrop that
shows through the transparent glass shell). **Plants are background-removed** to
transparent so they overlay the pot cleanly.

## Compositing
The stage/backdrop tone is sampled from the renders' baked background (`#2a2a2a`),
so the opaque pot squares and the glass interior blend seamlessly into the stage,
and the plant cutouts' anti-aliased edges have no visible halo.

Plant-over-pot placement follows the Figma alignment frames (nodes 196:32 plant /
196:25 pot): both frames are 396×396 and the plant frame's bottom sits **166px
above** the pot frame's bottom (dx 0). This lives in the single `LAYOUT` object in
`index.html` (`plant.dy = -166`), with per-variant overrides available via
`LAYOUT.perPot` / `LAYOUT.perPlant`. The awake frost/face is clipped to the glass
rectangle, also stored in `LAYOUT.glass`.
