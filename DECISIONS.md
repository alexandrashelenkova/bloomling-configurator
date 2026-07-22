# Bloomling Configurator — Decisions

Single self-contained `index.html`. No build step, no imports/exports, no external
requests. Deploys to Vercel as a static site as-is (the folder root is the site).

---

## Tech / delivery
- **Vanilla JS + inline CSS**, not React/Babel. The interactions are a small state
  machine (2 pickers + 2 sliders + a sleep/wake flag); vanilla is more robust for a
  "deployable as-is" static file — zero CDN/network dependency, so it can't fail to
  load a script. Everything is inlined.
- Pot is a **CSS-layer + inline-SVG illustration** (no photos required to ship),
  with an **optional photographic asset layer** that swaps in real renders when
  present (see below).

## State model
- Single `state` object `{bowl, plant, warmth, chat, awake}`.
- **No manual sleep/wake toggle.** `awake` is derived from which step the user
  touches: interacting with the Bowl/Plant pickers → **sleeping**; touching the
  Personality step (pointerdown / focusin / slider input) → **awake**. Default is
  sleeping so the chosen bowl reads through clear glass.
- Defaults: **matte-white bowl + Ficus plant** (matches the sleeping reference).

## The pot (layers, bottom → top)
1. `aura` — soft warm outer glow; brightens + scales on wake.
2. `shell-photo` — optional `<div>` background-image; hidden unless a render exists.
3. `base` — speckled cream-sand stoneware (layered radial-gradient specks + seam).
4. `bowl` — inner ceramic; color from the selected variant via CSS vars.
5. `cavity` — dark opening the plant rises from.
6. `bowl-tint` — tint overlay clipped to the bowl area (used only to derive
   non-white variants from a white photographic render).
7. `plant` — SVG silhouette; foliage rises above the pot (crisp), stem behind glass.
8. `rim` — warm sensor rim light; dim asleep, bright + gently pulsing awake.
9. `glass` — PDLC shell. **Sleep:** transparent, `backdrop-filter:blur(0)`, faint
   reflection streak → bowl visible. **Wake:** translucent warm-white fill +
   `blur(7px)` + inner glow. ~500ms transition = the hero moment. `-webkit-`
   prefixed; degrades gracefully where `backdrop-filter` is unsupported.
10. `face` — minimal **green** glowing almond eyes (SVG); hidden asleep.
11. `arm` — the projector **camera arm** (SVG): a slim ceramic stalk arcing over the
    pot to a small lens head, plus a soft **projection beam** down to the face. The
    lens is dark asleep and **lights green on wake** — reinforcing the "projected
    glowing face" story.

## Reference matching (renders described as sleeping = transparent glass / white
bowl / ficus; awake = frosted glass / glowing green face / rim light / camera arm)
- `./reference/` was **not present on disk** at build time despite the brief. Per
  "full gas, no questions," I matched the **textual** description rather than
  pixels: default Ficus, transparent→frosted glass, **green** face glow + talk dots,
  **warm** rim light, speckled stoneware, and the camera arm + projection beam.
- If real reference/asset renders arrive later, the swap mechanism below adopts them
  with **zero code changes**.

## Asset-swap mechanism (`assets/`)
Probed per `(state, bowl)` via `new Image()` on load and every state change:
1. `assets/pot-<state>-<bowlId>.png` (exact per-variant shell) →
2. `assets/pot-<state>.png` (white shell) + CSS tint overlay for non-white →
3. none → the drawn CSS/SVG illustration.
- Renders are the **shell only**; plant + face stay live vectors on top, so all 5
  plants and the full 3×3 personality keep working with any shell asset.
- A stale-response token guards against out-of-order probe resolution.
- `assets/README.md` documents the filename contract and image guidance.

## Bowl variants (5)
matte white, warm sand, sage, terracotta, charcoal — each a two-stop vertical
gradient (`--bowl-hi`/`--bowl-lo`). Non-white variants are also **derived
programmatically** from a white photographic render (via the `bowl-tint` overlay)
when only the white shell asset exists.

## Plants (5, fixed)
Monstera, Ficus, Succulent, Fern, Basil — distinct hand-written SVG silhouettes
built by small JS helpers, shared green palette, cross-fade on swap. No custom text
input. Chips reuse the silhouettes as minis.

## Personality (3×3 matrix)
- **Warmth** (3): caring · warm-teasing · playfully sarcastic.
- **Chattiness** (3): quiet · measured · talkative.
- Expression via **eye tilt/shape**: caring = soft upward arcs; balanced = neutral
  almonds; sarcastic = matched side-tilt + one narrowed eye. Chattiness drives green
  "talk" dots (0 / 1 slow / 3 fast).
- **9 hand-written intro phrases** in brand voice (warm, a little magical, never
  corporate), selected plant name substituted live. Phrase + expression update on
  every slider move.

## Design
- Cream `#f7f3ec` ground, warm terracotta accent, rounded geometry, generous
  whitespace. Sleep↔wake transitions 300–500ms. Two-column on wide screens (pot
  sticky left, steps scroll right); single centered column ≤880px.
  `prefers-reduced-motion` kills idle animation.

## Order CTA
"Pre-order Bloomling" → press-scale + a 14-particle warm glow burst → flips to a
green "Reserved — we'll be in touch" with a check + playful subnote. No real
checkout; idempotent (guards on `.done`).

## Verification
- Executed the page in **jsdom**: **0 runtime errors**, **26/26** behavior checks —
  chips, defaults (Ficus + matte white), camera-arm/beam/lens elements, green face
  CSS, no-asset CSS fallback, wake/sleep transitions, one-narrowed-eye sarcasm, 3
  talk dots, all 9 phrases distinct with correct substitution, return-to-picker
  re-sleep, and the CTA done state.
- Separately verified the **positive** asset-swap paths: an exact per-variant render
  is used with no tint; when only the white render exists, non-white variants fall
  back to it **with the tint overlay on**.

## Ship
- Its own git repo (separate from the `wireframes/` project). GitHub via
  `gh repo create`, deployed to Vercel as a **new** production project
  (`vercel --prod`), not attached to any existing project.

---

# Revision — wireframe reset + synced personality model (2026-07-22)

Deliberate reversal of the premium visual style. Everything below supersedes the
design/personality sections above; the pot-preview internals, asset-swap, plants,
and bowls are unchanged.

## Style reset → wireframe
- Removed the entire cream/soft/rounded/glow visual language for **page chrome**.
  New aesthetic: **white background, flat neutral greys** (`--line #e5e5e5`,
  `--mid #a3a3a3`, `--dark #525252`, `--ink #171717`, `--soft #d4d4d4`), black
  text, border-radius **0–4px**, no shadows on UI.
- **The only colour + softness on the page lives inside the pot preview** — the
  renders/derived shell, warm rim, green projected face, frosted glass, camera-arm
  beam, and the pot's warm aura. The speech bubble is treated as UI (flat, grey
  outline, no glow) even though it carries the pot's voice.
- Order CTA is a plain **black** button; on confirm it inverts to outline
  ("Reserved ✓ — we'll be in touch"). The celebratory burst is flat **grey**
  squares (no glow/colour), to respect the "colour only in preview" rule.

## Font — Urbanist, self-hosted (no CDN)
- Downloaded the Urbanist **variable** woff2 (latin) from Google Fonts to
  `fonts/urbanist-latin.woff2`. Google serves one variable file covering weights
  300–700, so a single `@font-face` with `font-weight:300 700` covers the whole
  range — no per-weight files needed. **No runtime `fonts.googleapis`/`gstatic`
  reference** anywhere; verified in tests.

## Layout
- **Single centered column** (`max-width:720px`). Pot preview is the centerpiece.
- **Removed** the two separate "Choose the bowl" / "Pick a plant" config cards.
  Replaced with **two compact arrow cyclers attached under the preview**:
  `‹ Bowl: <name> ›` and `‹ Plant: <name> ›`. Arrows cycle variants (wrap-around)
  and update the central pot instantly. **Cycling bowl/plant forces the pot ASLEEP**
  (transparent glass) so the chosen bowl reads clearly.
- Personality section sits **below** the pot, centered; order CTA at the bottom.

## Canonical personality model (mirror this into the app prototype)
The single source of truth for the character system. 8 presets, each with the
universal **Chattiness** slider (quiet ↔ measured ↔ talkative, 3 positions) plus
1–2 preset-specific sliders. Each slider is 3 positions. The **signature** slider
(marked `amp`) swaps in an amplified phrase variant at its max position.

| Preset | One-liner | Extra sliders (signature first) |
|---|---|---|
| Friendly | Easygoing and always happy to see you | Energy (mellow↔bouncy) |
| Drama queen | Every little thing is a season finale | Drama level (theatrical↔full opera), Self-pity (stoic↔tragic) |
| Grump | Grumbles a lot, secretly cares deeply | Crust (soft grump↔yelling at clouds), Hidden warmth (well-hidden↔leaks out) |
| Calm | Zen and gentle, unbothered by anything | Zen depth (gentle↔nearly monastic) |
| Cheerful | Sunny, peppy, glass firmly half full | Pep (sunny↔confetti cannon) |
| Shy | Quiet at first, warms up to you slowly | Openness (barely whispers↔almost comfortable) |
| Sassy | Quick with a playful little comeback | Bite (playful↔roast mode) |
| Wise | An old soul who speaks in tiny proverbs | Proverb density (occasional↔every sentence) |

### Phrase model
- **8 presets × 3 Chattiness levels = 24 base phrases**, each in the preset's
  voice, warm and quietly magical, with `{p}` = selected plant name substituted
  live.
- Plus **1 amplified variant per preset (8 total)**, used when that preset's
  **signature** slider hits its max position (e.g. Drama level = "full opera" →
  the "Roll the credits" line). Total **32** hand-written phrases. The signature
  slider is the one flagged `amp:true` in the data; the second slider (drama/grump)
  is a flavor dial that does not swap the phrase — keeps the total manageable per
  the brief's "where it matters most / author judgment".
- Selecting a preset **wakes** the pot (frost + green face + glow); the projected
  face expression is driven per-preset via `eyes:{l,r}` transforms (eye tilt/shape),
  and Chattiness drives the green "talk" dots (0 / 1 slow / 3 fast).

### Face expressions (eye tilt per preset)
Friendly/Cheerful = soft upward arcs; Drama = wide; Grump = low narrowed; Calm =
half-lidded level; Shy = small soft; Sassy = side-tilt + one narrowed eye; Wise =
half-lidded, faint downward.

## Verification (this revision)
- jsdom: **0 runtime errors**, **38/38** checks — self-hosted `@font-face` with no
  CDN, black CTA, two cyclers (wrap + keep-asleep), old config blocks gone, exactly
  8 presets with names/one-liners matching the app, finetune hidden until select,
  select-wakes, correct slider sets per preset (Drama=3, Sassy=2), per-preset eye
  expressions, all 24 base phrases + 8 amp phrases non-empty with `{p}` substituted,
  amp triggers on signature-slider max, talk dots by chattiness, CTA done state.

---

# Revision — real Figma photo renders replace the illustrated pot (2026-07-22)

The CSS/SVG illustrated pot is **removed entirely**; the preview is now composited
from real product renders pulled from Figma.

## Assets pulled from Figma
- File `KLRJyy5g05eK4RgZ99zlqy`, section `196:31`. Exported the 4 pot renders and 6
  plant renders (via Figma MCP `download_assets`, PNG @2× = 792×792), plus the
  alignment reference pot `196:25`.
- **Labels:** the Figma layer names are all auto-generated Gemini export strings
  ("Smart Plant Pot_…"), so I identified each variant **visually** and assigned
  labels: pots = Matte white (196:28), Sage (196:15), Terracotta (196:14),
  Charcoal (196:13); plants = Ficus (196:12), Fern (196:9), Basil (196:10),
  Succulent (196:26), Pilea (196:11), Monstera (196:7). "Basil" and "Pilea" are
  best-guess IDs (broad-leaf herb / Chinese-money-plant coin leaves); the rest are
  unambiguous. File→variant mapping is in `assets/README.md`.

## Reference/asset reality vs the brief
- The brief assumed transparent cutouts on a light-grey studio backdrop. The actual
  exported renders are **fully opaque with a dark `#2a2a2a` backdrop baked in** (the
  Figma canvas); only the alignment reference (196:25) carried the light-grey studio
  tone. The pots really are the Bloomling: an inner ceramic bowl inside a
  **transparent glass cylinder** on a speckled stoneware base — the backdrop shows
  through the glass.
- **Decision — dark studio stage.** To honor the brief's actual goal ("set the stage
  to match the backdrop so the glass blends seamlessly"), I sampled the renders'
  baked backdrop (`#2a2a2a`) and made the preview stage a subtle dark gradient
  (`#252525→#2f2f2f`). This is the tone the glass shows through, so it blends
  perfectly. A light-grey stage would instead have exposed the dark glass interiors
  and a dark cutout halo — i.e. *not* seamless. The dark studio panel is the only
  colour/softness on the otherwise-white wireframe page, per the brief.

## Compositing
- **Pots stay opaque** (base layer; their dark bg == the stage, so square edges and
  the glass interior blend with zero keying). **Plants are background-removed** to
  transparent (keyed from the dark bg via a distance+chroma alpha in `sharp`), so
  they overlay the pot with no square seam; residual dark edge fringe is invisible
  against the dark stage.
- **LAYOUT constants (single object in `index.html`).** Read from the Figma
  alignment frames (plant `196:32` over pot `196:25`): both frames 396×396, plant
  frame bottom **166px above** pot frame bottom, dx 0 → `plant.dy = -166`,
  `sceneH = 396+166 = 562`. Verified by compositing at that offset in sharp
  (`sw-*-332`): monstera/fern/pilea all seat correctly into the soil. Per-variant
  overrides supported via `LAYOUT.perPot`/`LAYOUT.perPlant` (none needed — all pots
  share identical framing: pot top y≈260, base bottom y≈684, cx centered; stem bases
  y≈620–638).
- **Frost/face clip.** The awake frost + green projected face + warm rim glow are
  clipped to the glass rectangle, stored in `LAYOUT.glass` (scene-1x coords
  `{top:291,left:107,width:182,height:185}`), positioned as % of the stage in JS.
- **Bowl arrows cycle the 4 pot renders; plant arrows cycle the 6 plant renders**
  (wrap-around). Browsing either keeps the pot **asleep**; touching personality
  wakes it (frost + face + rim glow). All 10 renders are **preloaded** on load so
  cycling is instant with no flicker.

## Optimization
- 2× PNG → WebP via `cwebp` (pots `-q 74`, plants `-q 72 -alpha_q 92 -m 6`). Sizes:
  pots 5.6–7.0KB, plants 7.8–57.3KB (fern largest); **all well under the 150KB
  target**, ~192KB for all 10. WebP-with-alpha is universally supported in 2026, so
  no PNG fallback was shipped (documented here as the deliberate call).

## Verification
- jsdom: **0 runtime errors, 26/26** checks — self-hosted font/no CDN, default
  pot-1/plant-1 with correct labels, LAYOUT-driven positions (plant top 0%, glass-fx
  ~46%×~33% at ~51.8% top), all 10 images preloaded, old SVG pot fully removed,
  cyclers wrap + keep-asleep across 4 pots / 6 plants, 8 presets, select-wakes,
  per-preset face + amp phrase + talk dots, CTA done state.
- Visual QA in `sharp`: seating sweep (terracotta+monstera, white+fern,
  charcoal+pilea) and the WebP round-trip composite confirm a photoreal seated
  result; an awake mock confirms the frost/face lands on the bowl at the LAYOUT
  glass rect.

---

# Revision — studio-grey page + personality synced to the app (2026-07-22)

## 1. Page background = studio grey (`#cfcec9`)
- Sampled the studio backdrop from an exported render's edge pixels (the alignment
  pot `196:25`, which kept the real studio bg): a warm light grey, **`#cfcec9`**
  (subtle gradient top `#ccccc6` → bottom `#d2d1cb`; used flat `#cfcec9`).
- Page, preview stage, and all section backgrounds are now this one continuous
  light surface; the previous white page / dark stage are gone. UI stays
  wireframe-neutral — borders/tokens retuned darker than the page so they read on
  grey (`--line #bdbcb6`, `--mid #8f8e88`, `--dark #4d4c48`, `--ink #191916`), black
  text, black CTA, selected preset inverted.
- **Glass-blend problem + fix.** The 4 variant renders had an opaque **dark
  `#2a2a2a`** backdrop baked in (only the alignment ref was light grey), so a light
  page would have shown dark glass interiors. I **recoloured each pot's dark neutral
  backdrop → the studio grey** (`sharp`: pixels with low chroma & low luma blended to
  `#cfcec9`, keeping the coloured bowls, incl. the dark **charcoal** bowl at lum≈74,
  and the bright saucer/soil). The pots stay opaque; their grey now matches the page
  exactly, so the transparent glass shell blends in seamlessly (still faintly visible
  via its highlights). The **plants were re-cut** from the dark bg with an
  **unpremultiply** decontamination (`F=(P−(1−a)·D)/a`), removing dark edge spill so
  cutouts have no halo on the light page. The baked contact shadow was recoloured
  away, so a soft CSS `drop-shadow` grounds the pot. Re-encoded to WebP (pots
  7.8–12.1KB, plants 7.9–59.1KB; all < 150KB).

## 2. Personality = exact copy of the app prototype
- Source of truth: `wireframes/index.html`. Copied **verbatim** into the landing:
  `SLIDERS`, `wordFor`, `HI`/`LO`, the entire `PERSONALITIES` constant, `personaByName`,
  and `sampleLine`. Verified byte-identical via `diff` (PERSONALITIES + SLIDERS).
  **Any future change must be made in BOTH files to keep them diff-identical.**
- Structure mirrored exactly: **6 presets** (Friendly · Drama queen · Grump · Calm ·
  Cheerful · Sassy) as compact cards (name + 2-word tagline: "Warm & easy",
  "Season finale", "Secretly caring", "Zen & gentle", "Sunny & peppy", "Playful
  bite"); **3 shared continuous 0–100 sliders** (Warmth / Drama / Chattiness) with
  the same 5-word spreads, the current word shown on the right, and the `lo`/`hi`
  end labels ("Dry↔Affectionate", "Understated↔Theatrical", "Rarely↔Often"); shown
  under the heading **"Fine-tune {preset}"** after a preset is chosen; **same
  per-preset defaults** applied on select (e.g. Grump 16/50/16).
- This replaces the landing's previous 8-preset / per-preset-slider / amp system
  entirely (Shy & Wise presets removed).
- **Phrase mapping decision.** The brief allowed remapping the old phrase matrix onto
  the app's slider set, but the app's `PERSONALITIES` already ships canonical
  in-character `lines` + a `sampleLine(k, tune)` function — so I use those **verbatim**
  (the truest "diff-identical" outcome) instead of my old matrix. `sampleLine`:
  drama ≥ 66 → `big`, else chattiness ≤ 34 → `terse`, else `base`; then warmth ≥ 66
  appends `warm`, warmth ≤ 34 appends `dry`. The app lines carry no plant-name token,
  so the landing no longer substitutes the plant name into the phrase (kept verbatim).
- **Restyle (no app green).** Same structure in the landing's neutral wireframe
  language: slider fill is black (`--ink`) not green, selected card = inverted black,
  greys/black throughout.
- The **Voice** section from the app is intentionally **omitted** on the landing.
- Landing-only addition (not part of the verbatim constant): an `EYES` map giving each
  of the 6 presets a projected-face eye expression; talk dots driven by the chattiness
  value (≥66 → 3, >34 → 1, else 0). Touching the personality section still wakes the
  pot; the phrase + face update on preset and slider changes.

## Verification
- `diff`: PERSONALITIES + SLIDERS byte-identical to the app.
- jsdom: **0 runtime errors, 28/28** checks — page grey / no white-or-dark bg /
  transparent stage, exactly 6 presets with matching names+taglines (Shy/Wise gone),
  3 continuous 0–100 sliders with matching names + end labels + per-preset defaults,
  "Fine-tune {preset}" heading, `sampleLine` output matches the app for Grump defaults
  and for high-drama/high-warmth/high-chattiness, verbatim `sampleLine` source present,
  face expression + talk dots, images preloaded + cyclers still sleep-on-browse, no
  voice section.
- Visual QA in `sharp`: all 6 sample combos + the WebP round-trip confirm the pots'
  glass blends into the continuous grey with clean, halo-free plant cutouts.
