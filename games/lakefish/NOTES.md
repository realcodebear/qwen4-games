# Lakefish — notes (marathon 25)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast at a marked target, watch the shadow
approach, click the instant it STRIKES, then win a tension duel: hold to reel, ease off on
surges and RUNS, tap out weed snags, shoo the heron. Land it -> it thrashes in the net while
the weigh-in card pays out. 17 trips, 12 species, 5 lures, endless Moonlight Session.

## Rounds 1-9 (compressed)
- **R1 feel:** rod with a real reel + bend, per-state camera, readable fight, line durability,
  guaranteed biter, slow-mo catch. **R2 art:** procedural sky, water, bloom/grade, instanced
  trees, per-species models. **R3 content:** 10 species incl. Old Boot, trips incl. ENDLESS,
  the HERON, WEED snags, trophy shelf, touch input.
- **R4 fun:** hookset graded PERFECT/GOOD/LATE, combo, THE RUN event, deep-water casting pays,
  real fish silhouettes, personal bests. **R5-6:** the duel became a real duel, hard camera
  cut per state, click-while-waiting is a TWITCH, a SHADOW meter, 3 lines per trip.
- **R7 art:** water shader, golden-hour sun + rim light, glare pass, cabin/campfire/shrubs/mist,
  pier props. **R8:** camera snap on hook, difficulty pass, lure choices, HUD console.
- **R9:** fight heading solved from the camera, fight lane clamped off the pier, the catch became
  a scene (leap + close-up + card), surge telegraph on the fish, heron framing, music pad.

## R10 — full playthrough polish
Fight pacing (fish lands in 5-8 s), cast target made real (arc, rings, distance label), STRIKE
camera on the pier, fight console with red zone, popups collision-stacked, heron swoops low,
payoff framing, fish shadows clamped, level-select polish.

## R11 — bugs, camera and first-10-seconds feel
Fish kept out of the pier/lens (killed the giant-fish-in-your-face bug), hooked-fish colour
restrained, fight camera punched in, surges take line even when released, the hookset window
became a shrinking ring + a label pinned to the bobber, the purple water stain bled out, LINES
row restyled, rod wind-up clamped.

## Round 12 (this round) — ART DIRECTION PASS
### The 10 worst problems I saw (25 screenshots: start, select, ready, wait, strike, duel,
### card, trophy, win, lose, night)
1. **The lake was a flat teal slab** filling 60 % of every frame. R11 had muted the ripple
   normals and bled the sky reflection out to kill a purple stain, so the water had no wave
   detail, no reflection, no glitter — it looked like painted plastic.
2. **The "day" sky was a bruise**: a magenta band (mid 0x7d5590) clashing with teal water.
3. **Fish were paper cutouts** — one flat colour + a pale blob stuck underneath, fins as cones,
   tail as a brown wedge, no eye. Every species looked like the same green leaf.
4. **The fishing line was a fat white arc** running off the top of the frame: a debug wire.
5. **Night and storm trips were near-black mush** — no moon path, no readable water.
6. **`LINES LEFT 🎣🎣🎣`** rendered as unreadable blue smudges (and `display:block` broke the
   icon row even after the emoji were removed).
7. **The pier lamp was a glowing white tower** in the middle-left of every daytime frame.
8. **Framing**: half the frame was empty water, the angler was cropped, no foreground story.
9. **The shoreline was a pale sand ribbon with a picket fence of toy cones** — no forest mass.
10. **STRIKE! was a 42 px gold word** floating over the horizon, far from the bobber it meant.

### What I changed
- **Water shader rewritten.** Three scales of ripple normals (plus capillary chop that fades
  with pixel size) at ~2x the old strength, a REAL sky reflection (fresnel up to 0.50, tinted
  0.58/0.74/0.90 so it stays water, not cloud), a deeper body (dark spine of colour in the
  troughs, turquoise shelf), stronger subsurface glow, a 3-lobe glitter path and a broken
  **sun pillar** lying along the water toward the sun. The lake finally looks like water.
- **All five palettes repainted** as photographed light: day = golden hour with a deep blue
  zenith and NO magenta; night = moonlit blue with a silver path; storm = cold slate; dawn =
  peach; fog = pale silver. Sand, grass and water colours re-tuned per palette.
- **Fish rebuilt.** New `skinTexture()` paints a canvas map per species — near-black spine,
  saturated flank, cream belly, species bars/spots, an overlapping scale grid, a lateral line,
  a dark cheek. The body is ONE 24x16 ellipsoid wearing it (roughness .34 / metalness .22 so
  scales glint); the pale belly sphere and the stuck-on marking blobs are gone. Fins are real
  membrane shapes (`finGeo`): a forked caudal, a dorsal sail, an anal fin and pectorals, with a
  tail stalk. New eye: gold iris, black pupil, wet highlight, plus a mouth line.
- **The line is a hairline** (0xaebecb @ 0.42, tension-tinted only while fighting).
- **Duel camera punched in again** (back 3.35->2.55, fov 39->36, look 94 % on the fish) and the
  hook colour multiplier relaxed to 0.86 — with a skin map, R11's 0.55 darkened every fish to
  a navy blob.
- **LINES** is now a dark plate with three drawn hook glyphs (CSS, no emoji), and `startLevel`
  sets `display:flex` so the row actually lays out.
- **Lamp is dark glass by day** (emissive 0.06, dim colour) and only lights at night/storm.
- **A dense 150-tree forest wall** now stands behind the beach, so the lake has a horizon and
  the frame has depth.
- **STRIKE** is a compact lit plate ("STRIKE! / CLICK NOW") pinned beside the bobber.
- Angler's chest rig is olive canvas instead of two orange cardboard boxes; the tackle box on
  the deck is dark steel-green instead of a bright grey placeholder box.

Verified: zero console errors on load, `#all`, and through level start / charge / cast / wait /
strike / duel / land / card / trophy / win / lose / night trip.

## Still weak (start next round here)
- **The wait phase is still the driest beat** (carried from R11): no wind, no drifting rises to
  twitch toward, no shrinking bite window on late trips. Biggest FUN gap, not a look gap.
- **No trip introduces a genuinely NEW verb** — heron/weeds/driftwood/frenzy are switches on one
  loop. No gear, no minigame, no species behaviour (pike should jerk).
- **Fish colour at distance**: the skin map reads well in the duel but a hooked fish 12 m out is
  still a grey pebble. Needs a species-aware rim light or a stronger flank value.
- **The angler is still a capsule with a ball head** — no face from behind, no cast recoil, no
  lean into the fight (arms pump only). The single biggest "this is a game about a person" gap.
- **Water at the horizon** still meets the sand in a fairly hard band; the far melt could be
  softer and the shore foam finer.
- **The weigh-in card is text only** — no portrait of the fish, no size comparison.
- **No music melody** — the pad is still a drone; no percussion, no per-trip theme.
- **Star thresholds untuned** for trips 15-17; nobody has traced them for 3 stars.
- **No stats / records screen** to chase between trips.
