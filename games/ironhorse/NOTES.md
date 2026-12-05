# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level
(1-3 min): weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge
crates, steam vents and rolling drums, time the swinging wrecks, jump the gun-car burst,
keep moving over the rotten deck, punch or stomp bandits, spend ADRENALINE, hit the loot
quota, beat the three score gates, reach the green gate. 3 hearts (+whisky), 3 stars, a rank
letter, best score in localStorage, level select, `#all` / `#lvlN` / `#win` / `#lose` /
`#lvlN+kind` / `#lvlN+kindoffNN` / `#adr`, `window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns` (R13), `rot` (R13), an optional `slick`, `ground` (trestle) and
`lip` (torn deck, x-aware — `groundAt(z,x)`). Pooled Points particles + rings, pooled
bullets / bombs / grenades, Web Audio sfx + wind bed + wheel clacks + a music bed, chase
camera, EffectComposer. Per-level `PALS[]` re-tints everything. `pickFoe(L)` reads a
level's cumulative `foes`. World spans Z0=-300..Z1=3050.

## OLD ROUNDS (compressed)
- R1 camera re-centred; NaN vx; rearGap; curb; underframes; speed streaks; telegraph; pause;
  jump buffer, coyote, squash/stretch.
- R2 art pass: canyon ribbon, river, sky dome, palettes, 2048 shadows, bloom+grade, rebuilt
  characters, plank/rock/wall textures.
- R3 content: coal/oil/drum/box/trestle cars, SHARPSHOOTER, whiskey+dyno, 6 runs (14),
  endless LONG HAUL, 5 palettes, level-select tips.
- R4 HURDLE/STACK/STEAM VENT, NEAR MISS + AIR risk engine with bullet-time, live star gates,
  FLAWLESS +2500, clack + boot audio, dithered grade.
- R5 legibility: wall tint, halo/bloom pull-back, hazard density, pop-up anchors,
  clack-sequenced music, star curve, menu framing.
- R6 dust-chase sign fixed, slide rebuilt, camera rig rewritten, jump juice, oil slick rework,
  scripted opening cars 2-5, HUD star pips + goal bar.
- R7 art direction: WALLX 64 -> 27, cap-rock terraces, two rock tints, sandstone texture,
  split-tone grade, rim flicker, level select.
- R8 content: THE TORN DECK (x-aware `lip`), THE SWINGING WRECK, THE BULL, THE THROWER,
  endless WAVES, camera crane over tall props, results crane.
- R9 WARM-UP ZONE, FOUR STAGES per run, RANK + scorecard, combo milestones, poles rebuilt as
  masts, `recoverFall()`, rings capped, rider banks/lags, danger thump audio.
- R10 wall UV retiled to ~13 m, gorge relit, scorecard count-up, start screen rebuilt,
  menu camera on the centreline, mast brackets, level select fits 720p.
- R11 fog 32-212 m, vertical rock staining, Z1 -> 3050, camera pulled back and lateral follow
  raised, the run starts with a whistle + dust rooster tail, opening cars carry a bag,
  pop-ups capped at 3, HUD FLAWLESS chip hides, ladder 13-16 fixed.
- R12 SHADOWS FIXED (`sc.updateProjectionMatrix()` — the game had never had one), real plank
  deck texture + grime decals, palette separation, PMREM RoomEnvironment for the metals,
  cliff rewrite (fewer beds, bold vertical columns), dust motes + light shafts + horizon
  buttes, colour discipline on trim/masts, brass HUD rail, cards behind the panels,
  lighter menu scrim, menu camera moved off the buttons, pop-up band moved up, hat-ring
  beacon fade fixed.

## ROUND 13 — NEW CONTENT: ADRENALINE, THE GUN CAR, THE ROTTEN DECK

### The 10 worst problems, as seen in the screenshots
1. **THE CLIFFS WERE STILL BRUSHED WOOD VENEER.** R12 blamed the texture, but the loudest
   stripe was in the *vertex colours*: `stain` was a 10 m sine of `wz` alone and `fine` a
   2.5 m one, so both painted perfect vertical lines down the whole 40 m face. Stacked with
   20 hairline fractures at alpha 0.58 and nine full-height dark washes in the tile, every
   wall was comb lines. Twelve rounds of "fix the cliff" had been fixing the wrong layer.
2. **THE SCORECARD WAS AN 8-ROW SPREADSHEET** (flagged as weak in R12 and never done).
3. **NO NEW MECHANIC IN FIVE ROUNDS.** R9-R12 were all polish; 17 runs differed only by a
   mix table, a width, a speed and a palette. The brief asks for content every round.
4. **THE GAME HAD NO SECOND VERB.** Jump / slide / punch / throw are all reactive. Nothing
   you could *choose* to spend, nothing to build toward, no "one more try" trigger.
5. **RUNS 12-17 HAD A 0 m WARM-UP** — a new player lost a heart inside four seconds with
   nothing on screen to explain it, and there was no way to heal past three hearts.
6. **THE CAMERA STILL ATE THE RIDER.** A water tank between the lens and the rider filled
   the bottom third of the frame; the R8 crane lifted 1.75 m but lifted the *aim point* with
   it, so it looked straight back down at the prop.
7. **THE MENU KEY-ART WAS RUINED BY A LOOT BEACON** — a full-strength additive halo and a
   bag mesh parked a metre from the lens: a giant yellow balloon on the rider's hat.
8. **THE ROTTEN / GUN CONTENT WAS UNREADABLE AT NIGHT** (first pass): dead-black planks and
   a dark emplacement vanished into the night palette.
9. **POP-UPS COLLIDED.** Two pills landed on the same pixels ("FLAV|BONKED!|LOST") because
   the anti-clash test only compared *other* pop-ups, never the wave banner.
10. **NO WAY TO LOOK AT NEW CONTENT.** Every new hazard sat 200-900 m into a run, so none
    of it could be inspected or balanced.

### What changed
- **ADRENALINE (new active mechanic).** CLOSE!, AIR!, K.O.s, loot and big air fill a meter
  (HUD chip, top left). At 50 % press **C** or **right-click**: 3.4 s of +34 % pace, **double
  score**, bullets punched out of the air instead of costing a heart, and the rider **smashes
  through hurdles, crates and coal** (hazard meshes now carry `hide` so they actually break).
  Blue spark trail, dust wake, screen flash, FOV kick, `adr` sfx, banner.
- **THE GUN CAR (new car + new enemy emplacement).** A sandbagged pintle automatic on a
  wagon: it tracks your lane with lag, spins up for 0.95 s (muzzle glow + a red tracer line
  laid down the deck + "GUN SPINNING UP"), then lays a 4-round low burst you must **jump**.
  Punch the gunner, blow the car with dynamite, or adrenaline through the stream — all
  score, all kill it. `updateGuns()`, pooled bullets, 520-particle budget unchanged.
- **THE ROTTEN DECK (new car + new floor rule).** Seven bleached slabs with black gaps that
  shiver for 0.5 s under your boots and then drop into the canyon (`updateRot()`,
  `groundAt()` now consults the segment state). Splinter particles, crack sfx, ring, shake.
  The only way across is to keep moving.
- **THREE NEW RUNS (17-19) + the endless mix.** *The Gun Line*, *Rotten Line*,
  *The Iron Gauntlet* (2.9 km, everything at once). Ladder is now 19 runs + LONG HAUL;
  menu, campaign bar and level select all pick the new count up automatically.
- **THE CLIFF IS ROCK NOW.** `stain` wavelength 10 m -> 30 m and amplitude 0.26 -> 0.15,
  `fine` cut to a whisper, both tied to height as well as z so a stain fades halfway down
  the face. Tile: full-height washes cut to half-height at a third of the alpha, fractures
  shortened and dropped from 0.58 to 0.17, and replaced with 26 big soft light/shade facets
  plus ten crisp ledge shadows.
- **SCORECARD IS A MEDAL CARD.** Four stat tiles (loot / K.O. / close calls / goals met) over
  a two-column tick list at 12 px — roughly half the height of the old spreadsheet.
- **FAIRNESS.** Every run now has a warm-up (130-320 m depending on the ladder rung) and a
  hurt rider finds a whiskey bottle about one car in five.
- **CAMERA.** Crane over tall scenery raised to 2.5 m and the aim point only follows 22 % of
  it, so the lens looks *over* a tank at the deck instead of back down at it.
- **MENU.** Loot beacons and near-lens bags are hidden outside play.
- **THE LOOT BAG IS A SACK NOW.** It was a plain sphere with a red ribbon — a featureless
  yellow ball and the most-seen object in the game. It is a lathed canvas sack with a cinched
  neck, a rope tie, two coin glints, and the emissive dropped from 1.0 to 0.35 so it stopped
  being a lantern at speed.
- **DEBUG.** `DBG.go(kind, off)`, `DBG.adr()`, `#lvlN+kind`, `#lvlN+kindoffNN`, `#adr`.

### Verified with shot.mjs
Zero console errors on: the menu, `#all` level select, run 1 (sprint/strafe/jump/punch/
dyno), `#lvl17+gunoff26` (gun car spin-up and burst), `#lvl18+rot` (rotten deck),
`#lvl5+adr` (adrenaline burst), `#lvl19` (Gauntlet), `#lose` and the new scorecard. 24
screenshots read.

### Still weak (round 14 starts here)
- **Nobody has played it by hand.** The gun burst, the rot timing and the adrenaline economy
  are all first-pass numbers; no bot has ever finished a run past level 3.
- **The gun emplacement is small on screen** — at 25 m it is a few pixels plus a muzzle
  flash. It needs a taller silhouette (shield plate, taller gunner) or a bigger telegraph.
- **The rotten deck is only legible in daylight.** Bleached planks read at night in the
  dusk palette but vanish in the two deep-night palettes; it wants an emissive crack glow.
- **The sack has no texture** — it is flat-shaded canvas colour. A drawn canvas map with
  stitching and a stencilled mark would finish it.
- **Pop-ups can still collide with the wave banner** (the big centred title).
- **The vanishing point is still a white haze** with no mid-distance layer between the
  train and the fog; the far third of every frame is empty.
- **The menu camera still runs the deck diagonally** and the rider is small behind the
  button row. It has been "fixed" four times and is still wrong.
- **No touch or gamepad input**; keyboard + mouse only.
- **Perf still unmeasured** after the shadow map, env map, motes, shafts and now two new
  systems. Check `DBG.stats()` before adding more.
