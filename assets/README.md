# assets/ — drop-in photographic renders (optional)

The configurator draws the pot with CSS + inline SVG by default. If real
renders exist here, the app swaps them in automatically **with zero code
changes** — it probes for the files below on load and on every state change.

## What the app looks for

Per `(state, bowlVariant)`, in priority order:

1. `pot-<state>-<bowlId>.png` — exact per-variant shell (best)
2. `pot-<state>.png` — the **white** reference shell; non-white variants are
   derived from it via a CSS tint overlay clipped to the bowl area
3. *(neither present)* → the drawn CSS/SVG illustration

`<state>` ∈ `sleeping | awake`
`<bowlId>` ∈ `white | sand | sage | terracotta | charcoal`

Example filenames:
```
pot-sleeping.png            pot-awake.png              (white reference pair)
pot-sleeping-sage.png       pot-awake-terracotta.png   (per-variant, optional)
```

## Image guidance (to match the drawn composition)

- **Transparent PNG**, pot centered, sized to sit in a ~340×400 frame
  (`background-size: contain; background-position: center bottom`).
- Render the **pot shell only** (speckled stoneware base + ceramic bowl +
  PDLC glass + rim). **Do not** bake in the plant or the projected face — those
  stay as live vector overlays so plant choice and personality keep working.
- `sleeping` = PDLC glass fully transparent (bowl visible).
  `awake` = glass frosted; leave the green face out (the app projects it).
- The camera arm is drawn as a vector overlay too; you can include it in the
  render if you prefer, but the vector arm will still sit on top.

Nothing here is required to ship — the derived versions make the whole flow
work end-to-end today.
