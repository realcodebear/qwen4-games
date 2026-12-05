# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (or the orange hazmat skip). 16 shifts + endless, 1-3 medals by
par time and two bonus contracts per shift.

## Older rounds (summary)
* **R1** — real gantry crane, one-button SPACE loop, ground reticle, pause, best-kg save, level grid.
* **R2** — bloom + graded finish, sky baked to PMREM IBL, lattice girder, operator cab, truck rebuild.
* **R3** — 12 shifts each adding one idea; HAZMAT + orange skip, fragile CRTs, prize brass, bulldozer
  patrols, telegraphed wind gusts, Endless Night.
* **R4** — yard tightened, weight ladder, two authored bonus contracts per shift, medal rule, chain
  multiplier, held-load tag, off-screen pad arrows, Web Audio music.
* **R5** — girder fade shader, camera as an operator's eye, reticle aim readout, live contracts.
* **R6** — killed the girder slash + phantom shadow, rebuilt camera framing, fixed 3rd star, DBG.auto.
* **R7** — art direction: palette re-grade, plate girder, bed rim shader, hologram reticle, HUD plates.
* **R8** — coil heat mechanic, 4 new late shifts, magnet skins, contact shadows / oil decals / ruts.
* **R9** — precision bullseye drops, magnet paints, auto-framing camera, curve rebuilt from measured
  bot rates, medal rating, HUD declutter, cinematic end shot.
* **R10** — the bed finally fills with real scrap clones under a work-lamp; camera tight on the load;
  footprint-tested edge arrows; win/lose push-in that rides with the truck; every screen keyboard
  drivable; grade lifted out of the mud; light wire rope.
* **R11** — bullseye ring and scoring zone made the same ellipse; hint legend fades after 14 s;
  slow-mo + hit-stop on the final load; plates lie flat in the bed; scrap wear map no longer bleached.

## Round 12 (this round) — FOCUS: visual quality and art direction

### The 10 worst problems (seen in shots of the menu, of play, and of a full bot shift + win/lose)
1. **The delivered pile was invisible.** The bed work-lamp ran at 26 units with decay 1.6 over a 20 m
   radius, so it blew the deck out to a flat yellow plate and ERASED the scrap sitting on it. The
   single most important feedback in the game — "look, my haul" — was a washed-out rectangle.
2. **Every piece of metal was black.** The whole yard is metalness .45-.95, the IBL was at .55, and
   the base scrap colours were 1-2 stops too dark for a sunlit sky. Drums, doors and the magnet drum
   all rendered as silhouettes; the delivered heap was literally dark.
3. **No light in the scene.** A 1.55 hemisphere + 3.9 key + 1.22 exposure gave one value everywhere:
   ground, crane, truck and sky all sat in the same brown band with no highlight anywhere.
4. **The camera was a solver, not a lens.** Every frame it binary-searched a distance that fitted a
   set of world points. Result across four consecutive test shots: a map at 34 m, then the bay out
   of frame, then the hook clipped by the top edge, then the truck filling the screen. No two shots
   had the same composition, and none of them were good.
5. **The aim point trailed the hook by half a second**, which at 12.5 m/s of gantry travel shoved the
   magnet to the frame edge every time you drove — the object you are controlling left the shot.
6. **The horizon was never in frame.** At the old elevations the top of the frame was 10-20 degrees
   below horizontal, so the game was a map of dirt: no sky, no sun, no atmosphere, ever.
7. **The distant ridge ring filled the top half of the screen** with bright saturated red boulders at
   170 m, and the mauve fog tinted everything they touched.
8. **A cold blue counter-rim light** (added for silhouette separation) turned the plate girder — 6 m
   from the camera — into a pale blue beam slashing diagonally across the middle of every shot.
9. **The end cinematic shot the back of the cab.** Eye-level pitch, the truck driving out of frame at
   5.5 m/s three seconds in, and half the panel a photograph of empty dirt. The loaded bed — the
   thing the player earned — was never actually shown.
10. **HUD collisions.** The chain readout sat dead centre-top, exactly where every world-space score
    popup and the held-load tag land, so "CHAIN x6 PAY x1.96" printed straight through "110 kg /
    TO THE TRUCK".

### Fixed
- **Bed lamp rebuilt as a pool, not a floodlight**: 8 units, 17 m range, decay 1.7, hung at 5.6 m, and
  it swells 11 → 24 as the load fills. The deck is a mid warm grey and the drop sides are a lit olive
  instead of near-black, so the pile has both light and contrast to read against.
- **Lighting re-rigged.** Key 3.9 → 5.4 hot amber, hemi dome 1.55 → 1.05 and much cooler (it is sky
  fill now, not a second sun), ambient down, warm back-rim 1.25 → 2.1. IBL .55 → 1.05 so the metals
  finally have a sky to reflect. Exposure 1.22 → 1.16 and a filmic highlight shoulder in the finish
  pass, so bright surfaces roll off to warm white instead of clipping to flat yellow.
- **Scrap palette authored at road-vehicle brightness** (can/drum/door/fridge/engine/axle/CRT all
  lifted), delivered tints now multiply UP (1.00-1.26) instead of down, and the ground texture is
  warm iron-ore dust with broad tonal drift instead of neutral static at 58x tiling.
- **The auto-framing solver is GONE.** `updateCamera` now runs a hand-authored rig: one fixed
  three-quarter angle (27 deg empty / 19 deg carrying), a fixed distance that breathes only with the
  cable drop and tightens on heavy loads, a fixed 34% aim bias toward the delivery bay, and a lean
  into the drive. Same composition every single time.
- **The aim point is nearly locked on** (11*dt instead of a 0.00002 exponential) — the hook stays in
  the middle of the frame while you drive.
- **Pitch dropped to 27 deg and the FOV set to 50**, so the horizon, the sun haze and the ridge line
  are in every shot. Fog pulled back to 135-340 m and warmed to 0xb0805e.
- **Ridge ring**: cooler, lower, pushed out to 215/300 m so the haze eats it and the crane is the
  subject again.
- **Blue counter-rim deleted**; the girder fade now kicks in twice as fast from the trolley.
- **Win/lose shot rewritten** as a high three-quarter crane shot that looks DOWN into the bed, and
  the truck now eases away (1.1 m/s rising to 3.5) instead of bolting, so the loaded bed is the
  subject for the whole time the results are read. Confetti is 2.4x bigger and thrown from over the
  bed plus a ground-level burst; the panel moved to the right edge.

## Still weak (honest, for round 13)
- **The plate girder still crosses the frame.** It fades by distance and by |x - trolleyX|, but from
  the new low camera it is a big rust slab through the upper third. It should probably be raised, or
  faded out entirely beyond ~10 m and replaced with the ground shadow trace.
- **The operator cab is a floating orange box** at the top of the frame with a white glass slab. It
  has no relationship to the girder and reads as a stray prop; it needs a proper cab frame or to go.
- **Delivered scrap is still dark** relative to the newly bright ground piles — the clones get the
  tint but sit in the bed's shadow. A second small fill light inside the bed, or a slight emissive
  lift on the deck, would finish the job.
- **The HUD bottom is still three widgets** (progress bar / prompt / fading legend) and the top is
  four plates. Nothing overlaps now, but there is no single visual family — one clustered console
  would look designed rather than assembled.
- **The sky is barely used.** At 27 deg it is a 15% strip of pale peach. Clouds, sun shafts through
  the gantry, or birds would give the top of the frame something to say.
- **The ground still has no authored layout** — six random mounds, no learnable landmarks per shift.
- **No touch / gamepad.** Keyboard only.
- **Curve is still calibrated to a bot, not a human**, and shifts 2-9, 11-13 are interpolated rates.
