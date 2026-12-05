# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, hold **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 16 levels, 3 skies,
civilians to panic, war blimps, barrage zones, 4 skins, 3 difficulties, stars + best scores,
`#all` unlocks everything, `#lv7` boots into level 7, **`#endless` boots ENDLESS RAMPAGE**.

## Rounds 1-13 (kept, summarised)
- **R1-R3** camera solver + camera-relative WASD, jump/slam, monster rig, trample/topple/rubble,
  HUD chips + minimap + threat arrows, pause; art direction (facade UV patch, podiums, roof caps,
  contact shadows, sky shader, asphalt, procedural hide, desaturated debris); ATOMIC BREATH, ROAR,
  artillery silos with ballistic shells, MECHA-GORILLA boss, night sky, persistent rubble, level select.
- **R4-R6** BONUS GOAL system, TRAMPLE RUSH dash, UnrealBloom, emissive night windows, killable gunships,
  adaptive score + ambience + heartbeat, slow-mo, grid level select; camera rewritten as a line-of-sight
  solver, HUD consolidated, local tactical minimap, stars + end panels; camera re-graded, beam cam
  broadside, dust rebuilt, destruction slabs, objective arrows.
- **R7-R9** film grade pass (split tone, vignette, grain), city BOWL, menu diorama, sphere-swept tail,
  coloured minimap, result card, paved spawn plaza; HUNTER DRONES, levels 12-13, mech OVERDRIVE,
  facade variation + shopfronts, popup system rebuilt; RAMPAGE meter + KAIJU FURY, three-wave army,
  difficulty setting, audio motifs, drone blips.
- **R10-R11** game-feel round: camera leads the run, `lensPart` (towers sink out of the way), neck +
  tapered tail, ATOMIC BREATH rebuilt (fat beam, flare, embers, scorch), FURY identity, RUSH wake,
  SLAM crater, RAMPAGE BEACON + arrow.
- **R12** art direction pass: street-level chase framing, corridor widening, facade tiles, kaiju skull,
  dorsal fins, night window emissives.
- **R13** content round: 170-citizen civilian system with panic/bowl-over + the `panic` goal, WAR BLIMP
  (cluster bombs, sky slam), OFF-MAP BARRAGE zones, cities 14-16, DBG autopilot + probes.

## Round 14 (this round) — REPLAYABILITY + READABILITY
### The 10 worst things I saw (before the fixes)
1. **No way to keep playing.** 16 one-shot cities and nothing after: no score attack, no chase, no
   "one more run". This was the single biggest hole in the game.
2. **The start screen was a wall of 14 lines of text** over a bright diorama. Nobody reads it; the
   controls were buried in prose and there was no one-line pitch.
3. **A collapsed building left a BRIGHT coloured plate on the street.** The squashed body of the tower
   (full footprint, saturated facade colour) turned the ruined half of the city into a picnic blanket —
   the single worst-looking thing in the game.
4. **The minimap was confetti** (every building in its own facade colour) so it communicated nothing.
5. **The camera was too high and too far**: the kaiju was ~15% of the frame and the play space read as
   a diorama rather than a 40 m monster in a street.
6. **World-space objective labels were bare text** floating on top of towers ("RAMPAGE"), which looked
   like a rendering bug.
7. **Endless-mode HUD would have inherited the campaign chrome** ("FLATTEN WAVE 3", a traffic goal
   ticking away in a mode with no goals).
8. **The score had no ceiling and no meaning** — money piled up with no record of the best run.
9. **No progression gate on the new mode**, so it would have been available on a fresh save with no
   reason to care.
10. **No test hooks for the new mode** — `DBG.st()` did not exist, so the shot.mjs autopilot could not
    drive or observe anything.

### What changed
- **ENDLESS RAMPAGE (new mode, the big one).** No clock, no flatten target — you die when the kaiju dies.
  A wave director escalates forever: tanks → helis → jets → silos (w3) → drones (w4) → blimps (w5) →
  mech (w7+), a barrage event every 3rd wave, a shorter fuse and faster tank fire every wave. Every wave
  pays cash scaled by wave number, refills 45% atomic charge and patches the kaiju up, so a good run
  survives longer by playing well. **THE CITY REBUILDS ITSELF**: at 50% flattened the rubble is swept,
  scorch cleared and every tower *rises out of the ground* (new `b.rise` animation) for a $2600+ payout —
  the level never runs out of toys to break. HUD becomes `ENDLESS WAVE n` + `NEXT WAVE` countdown.
  Best score **and** best wave in localStorage; unlocked at 4 stars; tile at the head of the level select,
  a button on the start screen, `#endless` URL boot, retry/R restart the run.
- **Start screen rebuilt** as a poster: one-line pitch, a six-card key legend (WASD / SHIFT / SPACE / F /
  Q / E), START RAMPAGE + ENDLESS RAMPAGE buttons, and a meta line (stars, cities cleared, endless best,
  stars left to unlock endless).
- **Rubble re-read as ruins**: collapsed bodies are now dark, shrunk to 62% of the footprint and mostly
  buried under the rubble mound.
- **Minimap rebuilt on one palette** — buildings are slate blue that brightens with height, dead blocks
  are dim brown; threats keep their colours. It now reads as a city instead of confetti.
- **Camera re-graded again** (CAMH 15.5→11.8, CAMD 46→39): the kaiju fills the frame and the street
  reads at eye level.
- **Objective arrow labels** got a pill background + border so they read as HUD, not stray text.
- **Test hooks**: `DBG.st()` (string state for shot.mjs `auto:`), `DBG.endless()`, `DBG.rebuild()`,
  `DBG.give(n)`, `DBG.end()`.

Verified with shot.mjs: start screen (fresh + with stars), level select with the endless tile,
ENDLESS autopilot 30 s (waves 1-2 fire, $13k, hp heals, no errors), forced city rebuild, and a full
level-1 run to the result card (2 stars, NEW BEST SCORE). **Zero console errors** in every pass.

## Still weak (round 15 starts here)
- **The kaiju model is the weakest asset.** From the new low camera it reads as stacked green blocks:
  no hands or feet shape, no neck taper, arms are paddles. A limb rebuild (tapered forearms, clawed
  hands, a longer neck and a proper jaw) is the biggest remaining visual win.
- **Endless has no mid-run variety yet**: waves escalate numerically but never change the *rules*
  (no "blackout wave", no "double-score wave", no mutator). Mutators are the obvious next depth add.
- **Endless pacing**: the first wave lands at 2.6 s and the interval is 27-29 s, so the middle of a run
  is quiet. Needs a "last enemy" bonus timer instead of a flat countdown.
- **Civilians are still capsules** (R13 carry-over) and are near-invisible at play distance.
- **Barrage zones are still plain rings** — no hatch fill, no countdown number (R13 carry-over).
- **Camera still climbs** to y≈31-38 when a tower blocks the lens; the 12-angle search needs hysteresis
  and a preference for sliding around a block instead of over it.
- **The vitals card is still four stacked bars** in the corner; a compact radial HUD would free the
  bottom-left third of the screen.
- **No touch or gamepad support**; no combo that links goals together; skins are colour swaps only.
