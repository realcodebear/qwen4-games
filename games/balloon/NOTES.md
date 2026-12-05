# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
Fifteen paper-cut canyons PLUS an endless mode, **THE DRIFT**. Fly the stone, ride the thermals,
scoop embers, thread the golden gates, dodge windmills / fire vents / wisps / carrion crows /
kiln fireballs / dust devils, and light the beacon. 3 stars + a letter rank + a best score
per canyon, 4 balloon skins and a separate endless best-distance record in localStorage.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO for testing.

## Old rounds, summarised
- **R1-R6** — unplayable demo -> a real game (flight model, camera, menus, juice, HUD, skins),
  then content (geysers, mills, gates, wisps), a beat-based course generator, a colour pass,
  real 3D instanced buttes.
- **R7** — art direction: stone fBm texture, cool accent light rig, 3-layer aerial perspective,
  the balloon rebuilt (lathe profile, gores, crown, cables, burner, flame), sky de-striped.
- **R8** — crows, kiln statues + fireballs, dust devils; 4 new canyons (15 total); THE DRIFT;
  deaths name themselves; hazard voices; fairer openings.
- **R9** — readability + juice: readable rings, `#floorshade`, toasts out of the play area,
  one consolidated HUD panel, best-score chip, combo drain bar, loss panel names the killer.
- **R10** — FULL-PLAYTHROUGH POLISH: EffectComposer + UnrealBloom + a custom grade pass; the
  lethal stone became the brightest warm thing in frame with an ink outline; the cloud deck was
  rebuilt as a ceiling; mill sails, gate halo and the summit-cairn beacon were rebuilt; fog
  pulled back; UI de-cluttered.
- **R11** — the near shoulder layer was inside the flight lane and read as lethal stone; it was
  pushed back and down, hazed cooler, and the camera lead / vertical framing were re-tuned.

## Round 12 (this round) — ART DIRECTION: rock, sky and horizon

### The 10 worst problems, all seen in screenshots
1. **The stone albedo was brown MOULD.** fBm blotches stretched over a 40 m butte looked like a
   cork board / damp pizza. It was on every rock in the game and was the single loudest
   "unfinished" tell left.
2. **The far range was a painted plane** — one ridgeline, one vertical gradient, full of
   scratch-like verticals. A flat slab with a straight top edge crossing the whole frame.
3. **A saturated pink "sea" sat on the horizon** behind every canyon. It killed the composition
   in every single shot and made the valley look flooded.
4. **The sky was bubblegum magenta.** Through ACES + the grade the theme stops came out as a
   hot pink wash across the whole lower sky.
5. **The valley floor was a flat orange sheet** with pebbles on it (flagged in R10, R11). The
   bottom quarter of every frame was an empty table.
6. **The near mesa layer was bright lavender PLASTIC** — 40% straight cool blue painted into the
   albedo, so background rock was the brightest, most saturated thing on screen.
7. **The whole palette was one hue** (R10's own top complaint): no cool accent survived in the
   mid-ground, only in the deepest shadows where nobody sees it.
8. **The thermal shafts sat at z=+2.4, in FRONT of the balloon**, at 0.62 additive opacity. On
   NIGHTFALL they bleached the entire frame to lavender and the lethal stone vanished.
9. **The night themes had no night.** The same 1.15 + 0.80 blue light rig used for the warm
   canyons turned a black-sky level into a bright violet room.
10. **The menus were magenta-purple cards** floating in a warm sandstone world (R10's own
    complaint, untouched).

### What changed
- **`stoneTexture()` rewritten.** The rock is now BEDDED, not blotchy: a warped stack of
  ~8 sedimentary beds, each with its own tone and a warm/cool nudge, a thin dark parting at
  every bed top, exfoliation shells (thin curved arcs, never circles), fine grit and only a
  whisper of fracturing. 512 px, anisotropy 8. The map is deliberately near-NEUTRAL in value
  and hue so the material `color` can push a layer warm (the lethal stone) or cool (the
  shadowed plateaus) from one texture.
- **`wallTexture()` rewritten as real buttes.** Three depth rows of discrete flat-topped mesas,
  each with a sunlit left face, a shadowed right face, a lit crest line, bedding on the lit face
  only, a talus skirt at the foot, and a hazed plateau base under the whole range. Far rows are
  LIGHTER and cooler (aerial perspective — the old code had it backwards). The continuous
  saturated pink base fill is gone.
- **The old "far jagged range" plane was deleted.** It was a 1200x60 quad tinted 72% toward the
  sky's salmon stop at 55% opacity: a featureless pale band that read as water.
- **The sky was re-graded.** The warm horizon stop is narrower and later, a cool violet wedge
  sits under it, and every stop is pulled 18% toward a dusty warm haze before it is drawn.
  `dawn` and `dusk` had their most magenta stops pulled back.
- **The valley floor has relief.** 26 rows across the valley instead of 6: two families of
  long wind-built dune ridges plus a cross-chop, a winding dry wash cut through it, and scree
  fans piled against the foot of the canyon wall. A new `groundSurf(x, wz)` mirrors the exact
  formula so every prop that stands on the ground sits ON the dunes instead of floating.
  The dunes fade to zero inside the flight lane, so the collision floor never moves.
- **The cool accent now lives in the LIGHT RIG, not the albedo.** `fill` 0.85 -> 1.15 and
  `skyFill` 0.55 -> 0.80, both a colder blue. Every shadow face on every rock is now
  blue-violet while every sunlit face stays warm — two hues in the frame, and the readability
  rule (lethal stone = brightest warm thing) still holds. The near/skirt albedos went back to
  dark and hazed.
- **Night is night again.** The cool rig is scaled to 42% on `night` themes and 78% on `storm`.
- **Thermal shafts moved behind the lane** (z +2.4 -> -4.5) and dropped to 0.38 opacity
  (0.55x on night); their motes to 0.45.
- **Every UI panel is cut from the canyon now**: fired-clay dark rock instead of magenta-purple,
  on the card, the level tiles, the chips, the HUD panel, the flight bar, the toast, the hint
  strip and the floor shade.

### Verified this round
Start screen, MEADOW DAWN (1) open / flying, THE MILLS (9), CROW FLIGHT (12), NIGHTFALL (7)
under the autopilot mid-run, THE DRIFT with a crash + "2 LEFT" toast, and the menus.
**Zero console errors** on every run.

### Still weak (start the next round here — be blunt about it)
- **The mid-ground plateaus are still too bright and too pink** on the warm themes; the lethal
  pale stone no longer dominates as hard as R10 intended. Darken `midCol` another ~15% and
  check it against a lit pillar in the same frame.
- **Composition is unchanged and still loose**: the bottom ~25% is empty dune and the top ~20%
  is empty sky. The camera should sit higher and the corridor should fill more of the frame.
- **The vegetation is still placeholder**: olive icosahedron blobs on sticks and single cones.
  They are the last obviously-asset-flip objects in the game. Dead trees with branches, and
  irregular merged scrub, would fix it.
- **There is a bare "lamp post"** — a thin trunk with a glowing orb on top — visible at the left
  edge of several shots. Unidentified; find it and fix it.
- **The floating score text (`+3 x3`) still spawns at the pickup point**, on top of the balloon.
- **THE DRIFT is still not truly endless** — the course is generated once for 1150 m.
- **No music variation**: one pentatonic bed for every canyon and the drift.
- **~140 lines of dead `if(false&&idx===N)` legacy layout code are still in the file** (R7 note).
- **The dust devil still reads as translucent plastic** and **crows still read as bats** (R8, R9,
  both untouched). The kiln statues are still bowls on pedestals.
- **The difficulty curve is still tuned by number only** — no human playtest data beyond the dev
  autopilot.
