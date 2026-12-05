# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
Fly eleven paper-cut canyons: thread the stone, ride the thermals, scoop embers, fly the golden
gates, dodge windmills / fire vents / hunting wisps, light the beacon. 3 stars + a letter rank and
a best score per canyon, 4 balloon skins in localStorage. `#all` unlocks everything, `#lvN` jumps to
a canyon, `#autoN` runs the dev autopilot (it prints WIN/LOSE). `window.__eb` exposes
startLevel / P / course / scene / world / st for testing.

## Old rounds, summarised
- **R1** — was unplayable; became a real game (flight model, camera, menus, juice, HUD, skins).
- **R2** — art direction: rock system, valley floor, cloud ceiling, thermal shafts.
- **R3** — new content: fire geysers, windmills, golden gates, hunting wisps; 11 canyons; pause.
- **R4** — beat-based course generator (12 beats), parallax walls, score + rank, wind + music bed.
- **R5** — colour/contrast pass: one warm sandstone tint, fog pulled in, dry vegetation.
- **R6** — the canyon became real 3D instanced buttes (3 parallax layers); stone texture rewritten;
  camera re-fit; capped crash setback; fog as a depth cue; speed streaks; night made playable.

## Round 7 (this round) — art direction: the rock stopped being wood, the balloon got built

### The 10 worst problems, all seen in screenshots
1. **The rock read as WOOD.** `stoneTexture` drew 26 long vertical wavy fractures running the full
   height of a 256 px tile; on a 40 m butte that stretched into continuous vertical grain. Every
   mesa looked like a plywood post. Six rounds of "less striation" tweaks had never removed the
   only directional element in the map.
2. **One hue everywhere.** Floor, plateaus, pillars, sky: all the same warm brown/orange at
   different values. Nothing told you which surface was facing which way. (Flagged in R6, unfixed.)
3. **The top third of the frame was a flat lilac slab.** `mkWall`'s far range was 75 world units
   tall with its ridge at y=30.5 — *above* the top of the frame — so everything above the near
   mesas was that plane's hazed rock body. There was no sky in the shot at all.
4. **The cloud ceiling was a white wash.** One flat `0xffeadb` colour on ~200 billow sprites,
   opacity 0.96, plus a 30-unit opaque haze band whose bottom edge crossed mid-frame. The brightest
   thing in every shot was a featureless grey-white smear.
5. **The balloon was a striped sphere in a bucket.** No gores, no crown, no cables, no burner. The
   one hero object in the game had never been art-passed and read as a placeholder next to the
   (now decent) world.
6. **No shadows and no directional contrast at all.** Sun 2.4 under hemi 1.7 + fill 0.35 meant
   every lit and shadowed face was within a few percent of each other. The frame was ambient-only.
7. **The camera-locked foreground ridge drew conifer and copse blobs** that, at 15 units wide and
   8 units from the lens, read as purple spikes stuck to the glass (bottom-left of every shot).
8. **The sky had horizontal scanlines.** `skyTexture` dithered with a regular 2 px grid over a
   16x1024 canvas that is then stretched to 720 px — the "dither" became visible striping.
9. **The dawn sky's mid stop was `#7a3d7a`** — a saturated magenta that, once the slab (3) was
   removed, filled the visible sky as synthwave purple.
10. **The near mesa layer sat at the same value as the obstacles**, so gameplay-critical stone was
    indistinguishable from scenery at the moment you needed to read it.

### What changed
- **`stoneTexture` rewritten around fBm value noise** (4 octaves, tileable hash, written straight
  into an ImageData buffer). Three mineral tones deliberately *close in value* — the contrast now
  comes from the sun, not the albedo. Bedding is a 6%-amplitude, badly-warped hint. Fractures are
  short (14-60 px) angular polylines, never full-height, never vertical. Plus salt-crust patches.
  Mesa UV repeat 1.3x1.7 → 3.0x5.0 so the noise is fine instead of smeared.
- **A cool accent light rig.** New `skyFill` (indigo, from above) and the `fill` light tripled to
  0.85 and recoloured per theme (`hemi.groundColor` too: 0x7c8ce8 by day, 0x3d4c96 at night,
  never warm). Sun 2.4 → 3.0, hemi 1.7 → 1.55. Every shadowed face is now blue-violet against
  warm lit faces — the frame finally has two temperature families instead of one.
- **Three-layer aerial perspective.** Mid plateaus desaturate into the haze and gain 13% blue; the
  near shoulders dropped 0.40 → 0.21 and the skirt 0.20 → 0.11. Depth is now carried by value AND
  hue, and the dark near silhouette makes the lit mid plateaus and the bright sky pop.
- **The far wall was lowered** (`ceiling+52` → `ceiling+24`, ridge fraction 0.42 → 0.30) so its
  ridge sits just above the flight lane and real sky is visible for the first time.
- **The balloon was rebuilt.** `LatheGeometry` over a keyframed radius profile (throat → belly →
  shoulder → crown) replaces the squashed sphere; 20-gore skin texture with per-gore cylindrical
  shading, seams, a load tape and a fabric weave; a torus crown ring and dark cap; a woven wicker
  basket with its own canvas texture and rim; 8 load-bearing cables from the throat ring to the
  basket corners; a two-upright burner frame with a metal housing; and a two-part flame (orange
  cone + white-hot core) that is now wired into the menu attract mode as well as the burn loop.
- **The cloud ceiling got per-billow instance colours**: violet-grey undersides through to warm
  sunlit crowns, opacity 0.96 → 0.90, and the haze band is 46 units tall at 0.42 opacity with a
  much longer fade so it has no bottom edge.
- **`fgTexture` rewritten** as an out-of-focus rock ledge that only covers the bottom two corners
  (corner-falloff alpha mask, strata inside, warm rim) instead of trees across the whole width.
- **Sky dither de-patterned** (9000 random single pixels) and the dawn mid stop muted to `#4e3459`.
- **Obstacle stone darkened and pushed violet** (0.26 → 0.19, `#33203f` → `#2a1636` at 0.55) so it
  reads against the now-dark near shoulders rather than blending with them.

### Verified this round
Canyon 1 autopilot played through (`#auto1`), canyon 6 played from the start, start screen, level
select, attract camera and win/lose paths exercised. **Zero console errors** on every run.

### Still weak (start the next round here — be blunt about it)
- **The bottom half of the frame is muddy.** The near shoulders are now near-black and the valley
  floor is a flat tan plane with a few green pebbles. It needs sunlit detail: a lit sand bar under
  the flight lane, scree, dry washes, and something that catches the low sun.
- **The cloud ceiling still smears.** Per-instance colour helped, but the billows are big soft
  sprites in horizontal rows, so at speed they read as streaks, not cumulus. Needs fewer, larger,
  more irregularly placed billows with a real dark base.
- **Obstacles still share the butte silhouette.** They are trapezoids too. A pillar should have a
  distinctly different read (thin, tall, fractured, with a hot rim) or the player is still guessing.
- **No post-processing.** No bloom on the embers/gates/beacon, no colour grade, no subtle grain.
  The lighting is better but the image is still "raw render".
- **The HUD was not touched this round** and is now the least polished thing in the game: the top
  progress bar floats over the sky with no anchor, and the chips are generic dark glass.
- **Difficulty is unchanged and still harsh early** (R6 note): the autopilot loses hearts in the
  first 12 s of canyon 2. The first 3 beats of every canyon should be hazard-free.
- **Death still never says what hit you** (vent? blade? wisp? stone?).
- **No geyser roar or wisp hum** — the hazards are silent.
- **No endless / bonus mode**; a finished canyon has no reason to replay beyond the best score.
- **~145 lines of dead legacy layout code** behind `if(false&&idx===N)` are still there. Delete.
