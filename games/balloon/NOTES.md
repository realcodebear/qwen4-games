# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
Fly eleven paper-cut canyons: thread the stone, ride the thermals, scoop embers, fly the golden
gates, dodge windmills / fire vents / hunting wisps, light the beacon. 3 stars + a letter rank and
a best score per canyon, 4 balloon skins in localStorage. `#all` unlocks everything, `#lvN` jumps to
a canyon, `#autoN` runs the dev autopilot (it prints WIN/LOSE). `window.__eb` exposes
startLevel / P / course / scene / world / st for testing.

## Round 1 — the game was unplayable; it became a real game
Flight model, camera, warning language, levels verified winnable, first art pass, juice, HUD,
skin selector, menus over a live attract camera.

## Round 2 — art direction pass
Rock system (hash-jittered tapered columns + stratified sandstone), valley floor aerial perspective,
cloud ceiling, mid-air clouds, thermal shafts, balloon 1.25x, foreground re-cut, HUD hierarchy.

## Round 3 — new content
Fire geysers, windmills, golden gates, hunting wisps; three new canyons (now 11); pause menu.

## Round 4 — density, a real canyon, score and sound
Beat-based course generator (12 beat types, one idea every 1.5-2.5 s, ember always on the safe
line), two parallax rock walls, ochre valley floor, ragged cloud deck, score + rank + best score,
wind that answers the flight, a pentatonic music bed, M to mute, sky banding fixed.

## Round 5 (this round) — full playthrough polish: colour, contrast and depth

### The 10 worst problems, all seen in screenshots
1. **The obstacle stone was pale grey-pink** (`color:0xd6c8c4`) so every column, spire and arch
   melted into the hazed background. In MEADOW DAWN you literally could not see the level.
2. **The near "canyon wall" was a featureless pale slab** filling the middle third of the frame.
   Its crest was drawn at 80% down a 512px texture on a 53-unit plane, i.e. ~31 world units — far
   above the ceiling — so you never saw a ridge line, only flat strata.
3. **No depth cue at all**: with the walls hidden the shot was a flat brown table under a blue sky.
4. **Bright green farm trees** (round 4 note, still true) in a rocky gorge — saturated `T.grass`
   crowns and conifers.
5. **The valley floor was still a patchwork quilt** — 46 hard-edged rectangles plus "plough lines".
6. **The far jagged range was a 60-unit-tall pale plane** at y=26 that covered the upper third with
   dead light haze and pushed the horizon into the middle of the shot.
7. **Fog (46→235) was far too bright and too far**, so the mid-ground washed to lilac and nothing
   had value contrast; the embers and the gate had nothing to pop against.
8. **The wall strata read as scanlines** — 34 perfectly horizontal bands at equal alpha, plus 50
   vertical fissures that turned into a scratchy barcode once tiled.
9. **No silhouette modelling on the ridge**: a ridge made of sine waves is a row of dunes.
10. **The near ridge colour came from `T.hills[0]`**, which is green in the day theme — the one
    band that fought every other colour in the palette.

### What changed
- **One warm sandstone tint for every canyon** (`stoneTint()`), night included, with a small
  emissive so the columns never go muddy. Obstacles now read instantly against any sky.
- **Canyon walls rebuilt with explicit world placement.** `mkWall` now takes a ridge *fraction*
  and a base Y, and the code comments the arithmetic that turns a texture fraction into a world
  height. Far range: pale, hazed, crest above the cloud deck. Near range: a dark warm ridge whose
  crest crosses mid-corridor, pushed back to z=-36 so it silhouettes instead of smearing.
- **`wallTexture` gained flat-topped mesa buttes** (14 wrap-around plateaus with near-vertical
  walls) on top of the rolling ridge, a stronger warm rim light on the crest, half the fissures,
  and strata/ledge highlights cut back so the wall stops reading as a barcode.
- **A near-layer shadow rule**: any wall with `shade < 0.6` is pulled into a deep warm shadow
  colour, and the mesh gets an explicit `nearTint` material colour derived from the theme, so the
  band behind the balloon is a controlled dark value in every theme.
- **Fog pulled in and deepened** (38→196, colour × 0.72). Mid-ground keeps its air but stops
  washing out.
- **All vegetation is dry**: conifers, broadleaf crowns and ground scrub now come from a khaki /
  olive palette instead of `T.grass`. Conifers slimmed and shortened.
- **Valley floor de-quilted**: hard rectangles replaced with soft radial blotches, plough lines
  replaced with soft erosion gullies.
- **Far jagged range toned down** (opacity 0.85→0.55, more sky-mixed, lifted to y=34) so the sky
  breathes again and the horizon sits where it should.
- `window.__eb` now also exposes `scene` and `world` (used to A/B the background layers while
  diagnosing problem 3).

### Verified this round
Canyon 1 autopilot **WIN 37.4 s**, 6/7 embers, 1/1 gate, score 2320, rank S, **60 fps**, three
stars, best score written to localStorage. Canyon 2 and canyon 10 played through the beat system,
canyon 7 (NIGHTFALL) at 60 fps, level-select / win panel / RETRY / `#auto` all exercised.
**Zero console errors** on every run.

### Still weak (start the next round here — be blunt about it)
- **The near ridge is still too flat.** It silhouettes now, but the mesa buttes barely read at
  game scale and the body is one dark value with faint strata. It wants real 3D mesa silhouettes
  (a few extruded/InstancedMesh buttes at z≈-30) rather than one textured plane, plus a lit
  west-facing face so it is not a flat cut-out.
- **The ground still shows tile seams.** `groundTexture` repeats 22×3 over ~530 units; the blotches
  I added are soft but the *river* and the repeat boundary are still visible as straight lines.
  Needs a seamless river or a much larger repeat with a second detail layer.
- **The camera still leaves the top ~25% as empty sky** in the low-ceiling canyons, and the
  lookAt `+2.6` offset pushes the whole flight lane into the bottom third. Re-fit the frame around
  the corridor rather than around the balloon.
- **~145 lines of dead legacy layout code** are still in the file behind `if(false&&idx===N)`.
  Delete them.
- **No endless / bonus mode.** Score and rank exist but a finished canyon still has no reason to
  replay beyond the best score.
- **The balloon is still a sphere + cylinder basket** with a single-cone flame; it is the one
  object that has never been art-passed.
- **Death feedback is thin** — the crash never says what hit you (vent? blade? wisp?).
- **No geyser roar or wisp hum**; the wind and music bed arrived in round 4, the hazard voices did not.
- **The cloud deck lip is still a soft white smear** with low value contrast; the collision line
  at the ceiling is only implied by a faint additive strip.
