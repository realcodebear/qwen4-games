# Sheepdog Round-Up - round notes

## Old rounds (summarised)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - R7**: 13 levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R8 - R12**: the bull, golden fleece, the gale, levels 11-13, the ground
  detail FRAGMENT SHADER, `camClear()`, prize-ewe rosette, tree band.
- **R13/R14**: the magpie (steal minigame), THE RALLY, levels 14-16, dog coat pass.
- **R15 - R18**: playthrough polish, THREE-QUARTER chase rig, one-press-to-play,
  THE CALL, minimap wedge, level-select tags, VISUAL PASS, THE CREEK.
- **R19 - R22**: gate waypoint, per-sheep identity, DOG COATS, HURRY, the gold
  CALL, rebuilt level select, light rig de-blued, screen-constant pops, crowd
  rig, the gateway is not blockable, gauges as recessed tracks, trees with
  tapering trunks, no ground marker under the dog.
- **R23**: THE FOX + its den, hay bales + trough as solid props, sprint made a
  resource, the 8x3 level grid.
- **R24**: BONUS GOALS, flock tonal variety, bark juice, mid-paddock cleared,
  the mill rebuilt, HUD collisions, dog lifted for dusk.
- **R25**: the dog rebuilt on collie proportions with a real gait; the canopy
  occlusion test made 3D; the chain bar became a countdown; a fence-pin
  watchdog. Round 1 went from 0 penned in 50 s to a 27 s win on the autopilot.

## Round 26 (this round) - focus: BUGS, CONTROLS, CAMERA, GAME FEEL
Shot log: title, level select, brief, first seconds, jog, sprint, bark, an
80 s `herd:` autopilot drive (twice, before and after the flock fix), a forced
win, a forced fail, dusk level 13, and a free-cam close-up of the dog.
**Zero console errors in every pass.**

### The 10 worst problems found this round
1. **Sprint was unusable.** Measured: 100 -> 2.3 stamina in 2.3 s, then a lock-out
   until 40. The bar is the loudest thing on the HUD and it was a lie.
2. **The dog was the lowest-contrast object in the game.** 0x5d5f70 ink on
   0x2a6130 grass at a 28-degree look-down: a mid-grey slab with all its cream
   underneath it. From the only camera that ever matters it was a blob.
3. **The chase rig was a survey rig.** 11.3 m back / 9.3 m up / 56-degree lens put
   the dog at 12% of frame height with the middle of the screen empty grass.
4. **A single stray ewe ate the round.** Measured twice: at t=40 s the round-up
   had penned 0 of 6 while one ewe circled the paddock at 40 m radius. The old
   stray pull needed `s.quiet > 3`, and quiet is reset every time a sheep is
   scared - the sheep you are working was the one sheep allowed to leave.
5. **The dog bulldozed sheep.** The leash fix in this round exposed it: a speed
   cap made a chased ewe a brick that the dog's own body pushed 60 m across the
   field (the positional separation was uncapped).
6. **The bark did not land.** A 0.4-alpha additive ring 5 m wide on sunlit grass,
   and nothing in the flock changed on the next frame.
7. **The sward read as camouflage.** Dark-green blotches under white wool killed
   the flock's contrast and swallowed the dog.
8. **Level-select hazard chips broke words** ("STO/RM", "THIEV/ES") on every card
   with three hazards - open since R15.
9. **The dog's head never looked at anything** and sat on a fixed -23 degree neck
   pitch, so the animal had no attention and no facing cue.
10. **Sheep parked on the dog's nose.** 1.55 m of separation is the visual
    half-length of the animal; at the gateway two ewes stood inside its shoulders.

### What changed
- **SPRINT IS A TOOL AGAIN (1).** 16/s out (six seconds of tilt), 22/s back, a
  0.35 s rest and a lock-out at 6 instead of 14. The bar now empties when you
  spend it and refills while you jog a corner.
- **THE DOG IS BLACK AND WHITE (2, 9).** Ink 0x2b2d3a / soot 0x191b25 so the
  silhouette cuts the sward; the marking moved to where the camera is - a cream
  dorsal stripe from withers to croup, a cream rump cap, cream socks. The tail
  plume is cream with ONE small coat tip instead of a red slab. The neck pitch is
  -0.17 instead of -0.40 (the head was aimed at the sky), and the head now TRACKS
  the nearest loose sheep, clamped to +-0.6 rad and eased - the dog watches the
  job. Idle ear twitch added.
- **THE RIG IS A CHARACTER RIG (3).** 9.5 m back / 7.5 m up / 50-degree lens, the
  anchor lead cut from 5.9 to 4.6 m, and a bark punches the lens in for a fifth of
  a second. The dog is roughly twice the size on screen it was.
- **THE FLOCK IS ONE ANIMAL (4, 5).** An unconditional leash: past 11 m from the
  flock centre a sheep STEERS home (its flee heading is blended toward the flock
  over 0.75 of the error) and gets a mild 0.4 speed trim - not a stop. The dog's
  positional separation is capped at 4.2 m/s of step, so a sprinting dog shoulders
  a sheep along instead of pushing it like a shopping trolley. Measured after:
  2 penned by t=30 s and 4 by t=90 s on the same autopilot that managed 0 and 4,
  and no sheep ever left the flock again.
- **THE BARK LANDS (6).** Shake 0.55, a third wave out to 9.5 m, a lens punch, and
  an instant reaction: every head within 15 m gets a fear spike, a squash, a wool
  tuft and (sometimes) a ring on the frame the button goes down.
- **THE SWARD IS A SWARD (7).** GRASS_DARK 0x3f8a3c / MID 0x5da844 / LIGHT
  0x93ce55 and the per-corner HSL swing halved. White wool now sits on green
  instead of disappearing into it.
- **THE CARDS SAY WHAT THEY MEAN (8).** One short hazard name per line
  (fox / creek / bales / bull / storm / magpie / wolf / lambs / rams / crows /
  mud), three lines max plus "+2 more", `white-space:nowrap` so no word ever
  breaks. Fixed 32 px tag box, so every tile is the same height.
- **THE DOG IS SOLID (10).** 1.95 m of separation with a tangential component, so
  a pressed sheep slides past the shoulder instead of standing on its nose.

### Still weak (honest list for round 27)
- **The round still takes too long to start.** Round 1 is 6 head / 104 s and the
  first 20 s are the dog finding the flock. The flock should start closer to the
  working half of the paddock and the first pen should be worth a bigger pop.
- **The endgame is still the weak minute.** With 2-3 head left the bot spent 40 s
  circling them 15 m from the gate. THE CALL and the rally exist but they fire
  late; the last two should start walking in from ~25 m, not ~9 m.
- **Dusk / night levels wash the dog out.** The black coat loses its contrast in
  the dark and reads light grey. The coat needs a tod-aware lift (or a rim light).
- **Threats hit before the player can act.** On level 13 a wolf took a sheep and a
  crow attacked inside the first five seconds. Hazards need a grace period.
- **No aerial haze.** The paddock, tree line and hills are still three flat bands;
  fog starts at 105 m, which is past everything that matters.
- **The windmill is still clipped** by the top of the frame and still pale.
- **The straw apron still spills** outside the pen with a hard polygon edge, and
  the fail camera can end up inside a wolf.
- **The flock still heaps at the gateway.** No lane / queue behaviour.
- **Bonus goals are still not tuned per level.**
- **The dog's tail still reads as a separate object** from dead behind at speed.
