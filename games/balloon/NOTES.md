# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**SEVENTEEN** paper-cut canyons PLUS an endless mode, **THE DRIFT**. Fly the stone, ride the
thermals, scoop embers, thread the golden gates, dodge windmills / fire vents / wisps / carrion
crows / kiln fireballs / dust devils / **cinder rain** / **THE BACKDRAFT**, grab the **caged
lanterns**, and light the beacon. 3 stars + a letter rank + a best score per canyon, 6 balloon
skins and a separate endless best-distance record in localStorage.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO for testing.

## Old rounds, summarised
- **R1-R6** — unplayable demo -> a real game (flight model, camera, menus, juice, HUD, skins),
  then content (geysers, mills, gates, wisps), a beat-based course generator, a colour pass,
  real 3D instanced buttes.
- **R7** — art direction: stone fBm texture, cool accent light rig, 3-layer aerial perspective,
  the balloon rebuilt (lathe profile, gores, crown, cables, burner, flame), sky de-striped.
- **R8** — crows, kiln statues + fireballs, dust devils; 4 new canyons; THE DRIFT; deaths name
  themselves; hazard voices; fairer openings.
- **R9** — readability + juice: readable rings, `#floorshade`, toasts out of the play area,
  one consolidated HUD panel, best-score chip, combo drain bar, loss panel names the killer.
- **R10** — full-playthrough polish: bloom + a custom grade pass, lethal stone as the brightest
  warm thing with an ink outline, the cloud deck rebuilt as a ceiling, mill sails / gate halo /
  summit beacon rebuilt, fog pulled back, UI de-cluttered.
- **R11** — the near shoulder layer was inside the flight lane and read as lethal stone; pushed
  back, hazed cooler; camera lead and vertical framing re-tuned.
- **R12** — ART DIRECTION round: bedded sedimentary `stoneTexture()`, real butte `wallTexture()`,
  the painted far range deleted, the sky re-graded, dune relief + a dry wash + scree fans on the
  valley floor (`groundSurf`), the cool accent moved into the LIGHT RIG, night is night again,
  thermal shafts moved behind the lane, and every UI panel recut from fired clay.

## Round 13 (this round) — NEW CONTENT: 2 hazards, 2 pickups, 2 canyons

### The 10 problems / gaps I set out to fix
1. The hazard vocabulary had stopped growing (R8 was the last new family): 15 canyons reused the
   same 17 beats. **Fixed:** 5 new beats — `cinders`, `cinderarch`, `lanterns`, `mend`, `run`.
2. **No collectible besides embers** — no defence, no recovery, no risk/reward choice.
   **Fixed:** caged paper lanterns — AEGIS (eats one hit) and MEND (mends a heart, or reloads the
   burner when you are already whole).
3. **Nothing could ever hurt you from above** — every hazard came from the side or the floor.
   **Fixed:** CINDER RAIN. The deck sheds burning cinders that fall on a diagonal, telegraphed by
   a scorch ring on the valley floor, and leave a burning floor pool for 1.35 s.
4. **No pacing pressure** — you could fly as slowly as you like; par was just a number.
   **Fixed:** THE BACKDRAFT, a wall of fire rubber-banded to your altitude.
5. There was never a reason to prefer the high road. Now there are two: the backdraft, and the rain.
6. Only 3 hearts and no way back, which made the late canyons brutal rather than hard. Mended
   hearts + an aegis make a long run survivable.
7. THE DRIFT had no new content and no pickups at all. **Fixed:** two new drift legs, cinder
   stretches, a lantern every 300 m, and the backdraft wakes at 620 m.
8. Only 4 skins for 51 stars of play. **Fixed:** Cinder (24 stars) and Verdigris (36 stars).
9. The checkpoint marker read as a **bare lamp post** (flagged in R10, R11 and R12). **Fixed:** it
   is now a post with a cross-arm and the lantern HANGS from the arm.
10. The level-select heading was hard-coded to "THE FIFTEEN CANYONS". Now it is generated.

### What changed
- **`CINDER RAIN` (canyon 16, `storm`).** `course.rains` marks stretches under the burning deck.
  `spawnCinder()` picks a landing point inside the stretch, solves the fall time, gives every
  cinder the same backwards wind (so its path is a readable diagonal entering from the FRONT),
  and refuses to spawn one that would pass within 5 m of the envelope. Pooled: 40 cinders
  (InstancedMesh + a stretched halo + a floor scorch ring) and 12 fire pools.
- **`THE BACKDRAFT` (canyon 17, `amber`; also in canyon 16's mix).** `P.wallX` is rubber-banded:
  `target gap = 8 + altitudeK*13`, closing at speed+6 and receding at speed-5, and deliberately
  kept INSIDE the camera frame — a threat you cannot see is not a threat. Built from a tiled vent
  column, two fire tongues, a smoke slab and a point light, with a red left-edge screen glow
  (`#bdedge`) and a `BACKDRAFT nnm` chip that turns red and pulses under 20 m.
- **Charms.** `course.charms`: caged lantern props with their own point light. Picking one lights
  a fresnel `shieldMesh` around the envelope; `crash()` spends the shield instead of a heart
  (shatter burst, shards, ring, hit-stop, 1.7 s of invulnerability) and shoves the wall back.
  New HUD chip `#aegis`; deaths and toasts name CINDER, FIREPOOL and BACKDRAFT.
- **Autopilot** now treats rain stretches as bad air and refuses to sit low on a backdraft canyon.

### Verified this round
Start screen, level select (17 canyons / 6 skins), MEADOW DAWN, CINDER RAIN under the autopilot
(cinders falling, pools burning, lanterns, gates), THE BACKDRAFT at 8 m and 28 m gap, and THE
DRIFT. **Zero console errors** on every run.

### Still weak (start the next round here — be blunt)
- **The backdraft wall still reads as a flame COLUMN, not a WALL.** It wants a real front face:
  a scrolling noise shader on a box, or three offset planes at different speeds, plus embers
  rolling along the ground ahead of it.
- **Cinder rain is not tuned.** The autopilot loses hearts to it constantly, so a human probably
  does too. The fairness check only looks at the straight line from the spawn point; it should
  respect the predicted path, and the 1.45-2.0 s fall time may need to grow.
- **There is still an unidentified flat blue box** on the ground near the trees in several
  `storm` / `night` shots (left of the balloon in CINDER RAIN). It is not a charm, not a mote and
  not a rock, and it reads as plastic.
- **The checkpoint lantern is better but still a glowing ball.** It wants a ribbed paper body.
- **THE DRIFT is still not truly endless** (1150 m, generated once).
- **No music variation**, and nothing musical for the two new hazards.
- **Mid-ground plateaus are still too bright/pink** on the warm themes (R12's own note).
- **Composition is still loose**: the bottom ~25% is empty dune, the top ~20% empty sky.
- **Vegetation is still placeholder** (olive icosahedron blobs and single cones).
- **~140 lines of dead `if(false&&idx===N)` legacy layout code** are still in the file.
- **The dust devil still reads as translucent plastic and crows still read as bats.**
- **The difficulty curve is still tuned by number only** — no human playtest data.
