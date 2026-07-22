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
