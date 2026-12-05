# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (or the orange hazmat skip). 12 shifts + endless, 1-3 medals by
time left **and** two bonus contracts per shift.

## Older rounds (summary)
* **R1** — real gantry crane, one-button SPACE loop, ground reticle, chain-combo bonus time, 8 levels,
  pause, best-kg save, level grid with stars.
* **R2** — art direction: bloom + graded finish pass, shader sky baked to PMREM IBL, rebalanced
  lighting, open lattice girder, operator cab, rebuilt truck, 512 px dirt, wear/rust on all scrap.
* **R3** — content: 12 shifts each adding one idea; HAZMAT bottles + the second (orange) skip pad,
  fragile CRTs with an integrity meter, prize brass, bulldozer patrols, telegraphed wind gusts,
  Endless Night mode, briefing toast, reframed camera, magnet point light.

## Round 4 (this round) — FOCUS: fun, depth, rewards, readability

### The 10 worst problems I could see (screenshots of menu, first seconds, drop, carry, truck,
### hazmat level, bulldozer level, win panel, level select, endless)
1. **The play area was enormous and the camera far away.** Yard 44 x 32 m, truck at x=24.5, camera
   17 m out: a drum of scrap was 20 px, you could never see the heap and the truck at once, and the
   loop was mostly dead driving.
2. **Late levels had no colour variety.** The scrap pool only ever used the top 3 types
   (white fridge / grey engine / brown axle), so shifts 6-12 were a field of pale bread-loaf boxes.
3. **The camera sat at girder height**, so the lattice filled the frame edge-on and hid the magnet;
   and a container could stand exactly between camera and load and block the view completely.
4. **No goals beyond "fill the truck".** One number, one bar. No sub-objectives, no medals to chase,
   nothing that made a second attempt interesting.
5. **The star rule was pure time**, so contracts/skill were never rewarded and the end screen had
   nothing to explain.
6. **You could not tell what you were carrying.** A 30 kg can under a 3 m magnet is invisible; the
   HUD chip in the corner was the only feedback.
7. **Chains only bought seconds.** Nothing rewarded planning a good route through the yard.
8. **Nothing told you where the truck or the skip was** when you were at the far end of the yard.
9. **Silence.** One hum plus a few blips, forever; no music, no urgency, no mute.
10. **The truck bed was a blown-out neon slab** (glow + chevrons + bloom) and every delivered load
   punched a black shadow-hole into it; the whole scene was dark, low-contrast brown mush.

### Fixed / added
- **Tight yard + retuned curve**: yard is now 32 x 25 m, truck at x=18.6, rails and bulldozer lanes
  and the hazmat skip moved in with it. Every level's target and clock were retuned for the shorter
  trips (800 kg/95 s … 6700 kg/118 s) so the difficulty curve still climbs.
- **Scrap pool now spans the whole weight ladder** (42% heavy, 32% mid, rest light) so a heap has
  real colour and shape variety; the white fridge was darkened.
- **Camera rebuilt**: higher, closer, and it now looks *over* the girder; it also walks itself back
  towards the magnet if a container is between them. Never leaves the runway.
- **BONUS CONTRACTS** — two per shift, authored per level (chain x4, clean run, all hazmat secured,
  prize hauled, big load, six loads, CRT intact). Chips under the HUD tick green with a chime and a
  confetti burst; "clean run" is only ever judged at the whistle.
- **New medal rule**: ★ win, ★ finish with 16% of the clock left, ★ both contracts. The end panel
  lists every reason as ★/✗ so you always know what the next star needs. Level cards show each
  shift's contracts and a total "x / 36 medals" line; `save.ct` remembers them.
- **Chain multiplier**: back-to-back loads now pay x1.16, x1.32 … on top of the bonus seconds, and
  the float text shows the multiplier.
- **Held-load tag** floats over the load (kg + FRAGILE/HAZMAT/PRIZE + where it goes).
- **Off-screen arrows** for the truck (green) and the skip (orange), clamped inside a box that
  clears the prompt bar.
- **Audio**: scheduled Web Audio shift music (bass pulse + minor-pentatonic arpeggio, 4-bar
  changes) through a master gain, plus a SOUND ON/OFF button and the M key.
- **Juice**: pulsing red rim when the clock drops under 12 s; 25/50/75% load milestones give
  +1.5 s, a ring, confetti and a chain note; endless waves now fire confetti, shake and a flash.
- **Look**: exposure/sun/hemi up, vignette down, bed glow and chevrons toned right down, delivered
  scrap brightened and no longer casts shadows into the bed, containers less bleached.
- Aim assist widened (truck +2.0 m, skip +2.6 m) so the small skip target is fair.

## Still weak (honest, for round 5)
- **The girder still cuts across the frame** when the magnet is under it; a fade-out of the girder
  near the camera, or a camera that drops below it while carrying, would read better.
- **Difficulty is still numeric.** Levels 6-12 differ by counts/weights; there are no hand-authored
  heap layouts, no "this yard is shaped like X" moments, and the bulldozer lanes are the same two.
- **No unlocks beyond levels.** Nothing to spend medals on: no magnet skins/upgrades (wider field,
  faster winch, second magnet), no truck paints, no yard variants.
- **Endless is still one number.** No wave table, no per-wave contract, no local top-5.
- **Music is a 4-bar loop** with no intensity ramp; it does not react to the clock, the chain or the
  wind, and it was never heard by ear (headless).
- **Touch/gamepad still missing**, and the drop action still has no aiming skill (the magnet just
  vacuums anything within 4.2 m).
- Contract feedback is instant for most contracts, so the "clean run" chip (which shows …) is the
  only one that feels vague; the HUD does not show live progress like "3/6 loads".
