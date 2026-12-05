# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES with perfect releases, fill the SKY FLOW meter
for a x2 score, beat par for 3 stars. WASD move, SPACE jump, Q/E turn camera, P pause, M music.
**12 skies** (three named challenges each) + an ENDLESS "SKY RUN".

## Round history (compressed)
- **R0–R3**: 6 levels → pendulum rope → star saves / level select → art pass → pads, wisps,
  updrafts, drifting isles, ENDLESS mode.
- **R4–R5**: 10 sky palettes, camera rewrite, score/flow, web-audio music, landing prediction,
  the correct PERFECT rule (bottom of the swing, not the top).
- **R6–R7**: generated 7–14-isle S-curved courses; sky shader + shader sun + grade pass.
- **R8**: SKY GATES, STORM MINES, skies 11–12.
- **R9**: perf (island baking, ~800 → ~60 draw calls), SKY FLOW meter, gate pillars + edge
  arrow, mine telegraph, 3 named challenges per sky.
- **R10**: far-isle "mesa" rewrite, glow tune-down, rope/player readability, HUD declutter,
  a real pause card, score retune.
- **R11**: the hooked-camera rewrite (framing guarantee), the crumble NaN (black cones), the
  far-isle size fix, the sky-rescue reel-in, the establishing shot, the clock retune, HUD
  layout, the bracket reticle, the honest PERFECT rule.

## R12 — VISUAL QUALITY AND ART DIRECTION. The 10 worst things I saw (shot.mjs, 14 shots)
1. **THE FRAME WAS ONE MUDDY MAUVE WASH.** Every sky rendered as the same brown-violet: the
   sky ramp went horizon→mid→zenith in three near-equal steps, so nothing was DARK, and the
   grade's smoothstep S-curve centred at 0.5 *lifted* the blacks. No tonal separation anywhere.
2. **THE ISLANDS WERE PLASTIC BARRELS.** 12 height rows blurred every strata band over a whole
   row and a 13 % jitter on 16 sides left a smooth cone with a violet gradient — literally the
   shape and colour of a plastic bucket with a green lid.
3. **THE PLAYER WAS A GREY SMOKE BALL.** Two additive sprites (2.4 m warm halo + 1.7 m cyan
   core) sat ON TOP of the suit, so the brightest thing in the frame was a blob that hid the
   character it was meant to highlight. Eleven rounds of notes said "needs an outline"; nobody
   had done it.
4. **THE HORIZON WAS FILLED WITH LAVENDER PAPER TRIANGLES.** The far isles AND the mid sea
   stacks took their colour straight from `CPAL.ra`, which every sky sets to a saturated
   violet/cyan, then mixed 40–96 % toward a *light violet* `farHaze()`. Neutral grey rock +
   neutral-grey distant rock = still reads as blue by contrast, so it needed both fixes.
5. **THE LOWER HALF OF EVERY FRAME WAS EMPTY.** The cloud sea was one fbm term with a flat
   darkening ramp — a smoke gradient with no structure, no lit tops, no depth.
6. **THE LAUNCH ISLE WAS A FLAT LIME PLATE** filling the bottom 40 % of the start frame: grass
   multiplied by 0.70 then lit by a 3.6 key clipped to yellow-white, cap AO only in the last
   58 % of the radius, and five 14-blade grass clumps on a 5.4 m isle.
7. **THE RELEASE PROMPT WAS RAW TEXT** floating over the cloud sea — unreadable half the time
   and it looked exactly like debug output.
8. **`rimRing` WAS AN OPAQUE CREAM BUBBLE** around the character (0.17-thick ring, 0.55 opacity,
   1.45× scale) precisely when you needed to see the swing.
9. **THE HUD WAS A DEBUG OVERLAY.** Five sizes of the same grey slab, mismatched radii, a 27 px
   timer, tiny unlabelled 5 px bars. Nothing said "designed".
10. **THE MENU CARDS WERE ONE FLAT PURPLE SLAB** with a 1 px border, over a menu backdrop that
    was the same mauve wash as the game.

## R12 — what I changed
- **SKY SHADER REWRITE.** Steep ramp (a zenith that genuinely goes near-black via an extra
  `*=mix(1,0.60,…)` darkening), a narrow hot horizon wedge, a **warm sun column** painted over
  the horizon, and a **layered cloud sea** built from three fbm octaves at different scales
  with a sun-facing lit top and cold shadow, a bright haze rim under the horizon line and a
  cold sink below. Plus high cirrus streaks. This is the single biggest change of the round —
  the frame finally has one dark anchor and one hot anchor.
- **LIGHTING CONTRAST.** hemi 0.52→0.36, ambient 0.16→0.085, fill 0.62→0.40, rim 0.55→0.34,
  backlight 1.15→0.82. Five lights all above 0.5 was why every surface was the same clay tone.
- **GRADE PASS REWRITE.** Real film curve: shadows crushed DOWN and cooled, highlights warmed,
  a gamma toe, tinted (not black) deep end, a stronger S-curve (0.80), an amber bloom-lift on
  bright pixels, vignette 0.62→0.92.
- **PLAYER INK OUTLINE.** Both halo sprites deleted. Every body mesh now gets a BackSide
  near-black sibling at 1.16× scale (shared geometry, `renderOrder:-1`, excluded from skin
  tinting). A real silhouette on every background, and it cannot wash anything out.
- **ROCK REWRITE.** `applyPal` now treats the sky's rock hex as a HUE HINT: desaturated 68 %,
  pulled to a stone value, biased warm (`_stone()`). Strata step 1.16/0.82 → 1.34/0.64. Body
  12 → 22 height rows, jitter 13 % → 20 % plus a second higher-frequency wobble.
- **FAR SCENERY, NEUTRAL STONE.** `makeFarIsle` and the mid sea stacks now build from a
  near-neutral `FR/FB` (68 % toward their own luma) instead of the raw palette violet. Facet
  light term 0.80+0.42 → 0.52+0.86 with a *0.62 darkening so they read as silhouettes, haze
  mix cut to `dep*0.42`, and `farHaze()` itself desaturated 60 % with a warm dust bias.
  Far isles also get a per-isle vertical stretch and width, so the skyline is buttes/spires/
  shelves instead of fifteen copies of one mesa.
- **GRASS.** g1/g2 multiplied 0.70/0.62 → 0.50/0.44; cap AO ramps from 0.16 of the radius and
  reaches 0.92 at the rim; 5 → 9 denser tuft clumps plus a 14-piece scatter of pale seed-heads.
- **HUD/MENU SKIN.** One glass plate for everything: dark gradient, warm hairline brighter on
  the top edge, a 2 px amber accent bar on the left, 10 px radius. Bigger timer with an amber
  underline. Menu `.box` gains an amber top rule, an inner floor glow and a 3-layer title
  shadow; the menu backdrop is darker so the scene behind reads.
- **CRUMBLE ISLES WERE SELF-LIT ORANGE CONES.** `MAT.crumble` had `emissive:0x64200a` at
  **0.85** on top of the vertex colour, so they glowed louder than the gold rings. Emissive is
  0.32 now and RUST_A/B went from 0xc07038/0x5e2a18 to weathered 0x8a4e2c/0x40200f.
- **PROMPT IS A CHIP**, and the hot state is a filled amber pill. Ring distance tags are quiet
  9 px ticks now instead of chunky gold diamonds on the ring. `rimRing` is a hairline
  (1.06–1.11, 0.42 opacity).

## Verified with shot.mjs (zero console errors in every run)
Start card · level select · establishing shot · play camera · hooked swing with the anchor and
the reticle in frame · AURORA RIFT (sky 12) · win panel · lose · SKY RUN endless.

## Still weak (honest — R13 starts here)
- **THE LAUNCH ISLE STILL OWNS THE BOTTOM 40 % OF THE START FRAME.** The cap AO and the seed
  scatter helped but the real fix is the CAMERA: at level start it looks down onto the isle.
  A lower, more forward start camera (or dropping the launch isle to r≈4.2) is next.
- **A BIG SOFT GREY DISC still draws behind the player in the air** (visible bottom-left in
  shots/skyhook-14-02-swing.png). It is a prediction/shock ring drawn far too large and grey.
  Find it and fix it — it is the last obviously wrong thing in a swing frame.
- **THE CLOUD SEA IS BROWNY.** The structure is right now but the lit tops take the sky's own
  horizon colour, so on warm skies it reads as smoke rather than cloud. It needs a cooler,
  whiter lit top and a touch more contrast between band and gap.
- **FAR ISLES STILL READ COOL NEXT TO A WARM SKY.** The vertex colours are provably neutral
  (DBG.pick reports 0.24/0.24/0.24) but simultaneous contrast makes them look blue-grey. A
  real fix is a per-sky warm/cool bias matched to the sky's own sun colour, not a global haze.
- **Difficulty is still "more traps of the same kind".** No sky changes the RULES (one ring
  only, no glide, a moving beacon, a headwind the whole way). Biggest content gap left.
- **The player is readable but still small** (~55 px) and the outline is uniform — no rim light
  from the sun side, so it reads as a sticker rather than a lit character.
- **No touch controls**; aim assist is mouse-only.
- **Endless SKY RUN has no unlock ladder** — the ranks print but nothing is saved per rank.
- **Sound is thin**: ~20 one-shot tones, no swing whoosh tied to speed, no music duck on the
  win panel, and the wind bed never changes character between skies.
- **The autopilot is still a weak test proxy**: it 3-stars sky 1 without ever missing.
