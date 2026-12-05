# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**SEVENTEEN** paper-cut canyons PLUS an endless mode, **THE DRIFT**. Fly the stone, ride the
thermals, scoop embers, thread the golden gates, dodge windmills / fire vents / wisps / carrion
crows / kiln fireballs / dust devils / cinder rain / THE BACKDRAFT, grab the caged lanterns, and
light the beacon. **Every canyon carries THREE BOUNTIES** (R14): bank both and you take 3 stars.
3 stars + a letter rank + a best score per canyon, 6 balloon skins, endless best-distance record.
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
- **R13** — NEW CONTENT: cinder rain (falling cinders + burning floor pools), THE BACKDRAFT
  (a rubber-banded wall of fire), caged lantern charms (AEGIS / MEND), 2 new canyons, 2 new
  skins, 5 new course beats.

## Round 14 (this round) — FUN AND DEPTH: bounties, chains, and a colour reset

### The 10 worst problems I found (screenshotted first, judged harshly)
1. **One goal per level, two vague stars.** Reaching the beacon was the only purpose; stars came
   from "70% of the embers" and "under par" — neither of which the player was told about.
2. **No mid-run goals.** Nothing happened on screen between "fly right" and "you won".
3. **No replay hook per canyon.** The level-select card only showed a best time.
4. **Near misses paid almost nothing** (a flat +30 and heat) so skimming stone — the riskiest,
   most skillful thing in the game — was not worth doing.
5. **Chains had no milestones.** The x-combo counter ticked silently; a x10 chain felt like a x2.
6. **The background rock was lavender PLASTIC.** `coolC 0x7d8ad8` was lerped 30-46% into the
   *albedo*, so every mesa turned into a bright violet slab at the same value as the sky — this
   was also the "unidentified flat blue box" that three previous rounds could not identify.
7. **The lethal stone was bleached to bone white** (46% `#f0dcc0`), so every pillar and arch
   read as painted plaster / cardboard, not rock.
8. **Vegetation was a ball on a stick** — one icosahedron per tree, identical scale, flat colour.
9. **No climax.** The beacon catch was a burst and a panel; nothing slowed down, nothing landed.
10. **Nothing told the player what to do in the first five seconds** beyond "hold space".

### What changed
- **BOUNTIES — three named goals on every canyon** (`OBJ`, `bountyFor`, `tickBounty`). One about
  the flight (all embers / all gates), one about what the canyon teaches (lanterns, firebreak,
  cinder-free), one about discipline (close shaves, a x8 chain, no hits). They live in the HUD
  under the burner bar and **tick off live** with a pop, a chime, a ring and a score payout; the
  fail-only ones (FLAWLESS / FIREBREAK / CINDER-FREE) cross themselves out the instant they are
  lost, with a low tone. **Stars are now `1 + bounties banked`**, so 3 stars means "did the thing
  properly", and clearing all three pays a +900 CANYON MASTERED bonus.
- **Rewards and progression.** Bounties are banked in `save.obj[i]` as a bitmask and stamped on
  the level-select card as three badges (`EMBERS / GATES / SHAVES`…), so you can see what a
  canyon asks for *before* you fly it. The win panel shows the full breakdown (met +bonus /
  MISSED), so a run always ends with a concrete "next time I'll…".
- **Risk now pays.** A close shave feeds the chain, resets its timer, and pays
  `30 + combo*18 + shaveStreak*12` with a rising `SHAVE x4` popup; every 4th shave adds a chime,
  a ring and a shake. Chain milestones (4/6/8/12/16) fire a chime, a burst and a `x8 CHAIN` callout.
- **Slow motion.** `slowT` scales the whole sim: 1.0 s at 0.34x when the beacon is caught and
  0.7 s when the last heart goes. The catch finally has a beat of weight.
- **Colour reset (the big visual fix).** The cool accent is out of the albedo for good:
  `coolC` is now a slate `0x5f6486` at 15-26% and a new warm `dustC 0x9a7458` does the hazing.
  Mid plateaus 0.50, near shoulders 0.21, skirt 0.19 — warm terracotta rock, cool only in the
  crevices, and the three layers still separate by VALUE. Lethal stone drops to
  `0.76 * tint + 30% #f2cfa0`: still the brightest warm thing, now sandstone instead of plaster.
- **Trees rebuilt.** Trunk + **four overlapping canopy lobes** at different heights/radii on a
  leaning trunk, with per-instance colour variation (InstancedMesh, 34 trees x 4 lobes).
- Copy: the start screen explains the bounties, and canyon 1 toasts them at 3.6 s.

### Verified this round
Start screen, level select with bounty badges, MEADOW DAWN, STONE ARCHES, CINDER RAIN, CROW
FLIGHT and THE BACKDRAFT under the autopilot, and a **full win** (2 stars, bounty breakdown
panel). **Zero console errors** on every run.

### Still weak (start the next round here — be blunt)
- **Bounties are hand-authored, not level-aware.** `bountyFor()` only inspects hoops / charms /
  rains / chase. A canyon could still ask for CHAIN on a level with no embers nearby, or
  FIREBREAK where the wall barely wakes. It should read the actual beat list and pick goals the
  course can genuinely support, and the goals should scale with the canyon number (shaves 6 -> 10).
  (Backdraft canyons are hard-wired to FIREBREAK, judged only after 4 s of being hunted, goal 17 m.)
- **No difficulty tuning data.** Everything is still tuned by number. The autopilot wins most
  canyons with 3 hearts; a human probably does not. Add a real "expert" pass or loosen par.
- **THE BACKDRAFT still reads as a flame COLUMN, not a WALL** (flagged R13, still true). It wants
  a real front face: a scrolling noise shader on a box, or three offset planes at different
  speeds, plus embers rolling along the ground ahead of it.
- **THE DRIFT is still not endless** (1150 m, generated once) **and has no bounties at all** —
  the endless mode is the one place with no goals beyond distance. Give it per-leg bounties.
- **Cinder rain is still untuned**; the autopilot loses hearts to it. The fairness check only
  looks at the straight line from the spawn point, not the predicted path.
- **Composition is still loose**: the bottom ~25% is empty dune and the top ~20% empty sky. The
  camera should tilt down a little and the flight lane sit higher in frame.
- **The checkpoint post still reads as a pale paper plank** in the lower right of several shots —
  it is not the culprit (that is the lethal stone), but the post itself is still a glowing ball.
- **Dust devils still read as translucent plastic and crows still read as bats.**
- **No music variation** and nothing musical for the two newest hazards; the bounty chime reuses
  the pickup voice.
- **~140 lines of dead `if(false&&idx===N)` legacy layout code** are still in the file.
