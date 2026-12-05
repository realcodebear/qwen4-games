# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 19 levels, 3 skies,
civilians to panic, war blimps, barrage zones, **subterra worms + the SUBTERRA TITAN boss (R18)**,
4 skins, 3 difficulties, stars + best scores,
`#all` unlocks everything, `#lv7` boots into level 7, **`#endless` boots ENDLESS RAMPAGE**.

## Rounds 1-15 (kept, summarised)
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
- **R14** ENDLESS RAMPAGE mode (wave director, self-rebuilding city, best score/wave), start screen
  rebuilt as a poster, rubble re-read as ruins, one-palette minimap, camera re-graded, objective arrow
  pills, DBG.st()/endless()/rebuild()/give()/end() test hooks.
- **R15** vitals slimmed, 5-column level select, hint pill, minimap plates.


## Round 16-17 (kept, summarised)
- **R16 bugs/camera/feel.** The "sticky notes" over the ruins were `shopMesh`/`awnMesh` missing from the
  `instanceMatrix.needsUpdate` list. The camera was rewritten as ONE low spring arm (10 angles, dolly-in
  only, never cranes), the atomic breath became an opaque blue laser held broadside by the camera, ruins
  lost their bright podium plates, sinking blocks always finish (`sinkSet`), the minimap was re-scaled to
  68 m radius, the vitals card was slimmed, and ENDLESS was un-winable-in-3-seconds (empty `OBJ` +
  `goalsDone()`).
- **R17 art direction.** `BUILD_COLORS` confetti replaced by per-sky `PALETTES` (warm sand/cream/clay +
  cool slate neutrals + ~20% accent blocks); the blue glass bay that tinted the whole city blue became a
  neutral value ramp; the dead `fill` light became a rim/back light that follows the kaiju; the hide got a
  real scale pattern + a third skin tone; 9 thin crest cones became 7 chunky ones; arms keep their splay;
  clouds are unlit, tinted and drifting; the minimap got an instrument frame; daylight exposure re-graded.

## Round 18 (this round) — NEW CONTENT: THE CITY HAS A NEST
### The 10 worst things I saw this round
1. **The game had no new idea in it.** 16 levels, 6 enemy types, all of them introduced by round 13 and
   none of them interacting with each other. Everything was re-shuffled difficulty, nothing was new.
2. **The camera still surveyed the city.** At CAMD 46 / CAMH 14.5 the lens sat 28 m up and looked down at
   the rooftops; every shot read as a board game, not a monster in a street.
3. **The spawn plaza was a blank cream disc** in the middle of the opening shot of every single level.
4. **The muzzle flare was a solid white ball** that swallowed the kaiju's head whenever the breath fired.
5. **Barrage zones were a plain ring** with no fill, no hatch and no idea how long you had left.
6. **Nothing threatened you from below.** Every enemy in the game attacks from the street or the sky, so
   the best tactic was always "walk in a big circle".
7. **A worm-sized object could end up inside the camera.** (Found while building the new enemy: the chase
   arm only knew about buildings, so a risen worm put solid chitin over half the frame.)
8. **The worm model was 20x too big** — head children (jaw, eyes, spikes) were added to a mesh that was
   itself `scale.setScalar(r)`, so they inherited the radius twice. First look: an orange log across the
   whole sky.
9. **The worm body was one smooth log** with no readable segmentation from the chase camera.
10. **Endless had no mid-run variety** and never saw the new threat.

### What changed (new content first)
- **NEW ENEMY: SUBTERRA WORMS.** They travel UNDER the city — a dust plume and a moving red marker chase
  you down the street — then the ground bursts open (shockwave, scorch, thrown slabs) and a banded,
  spiked worm rears up 30 m to slam you. States: `burrow -> rear -> slam -> sink`. Killable with ATOMIC
  BREATH, a SLAM on the hole (which shakes it out of the ground), or by RUSHing through it. New bonus
  goal type `worm`. New DEBUG hooks `DBG.worm(n)`, `wormNow()`, `wormInfo()`, `titan()`.
- **NEW BOSS: THE SUBTERRA TITAN.** A 3x worm with a boss bar, 1500 hp, it spits ballistic shells while
  it rears and its slam throws six off-map shells. Level 19 sends it 14 s in.
- **THREE NEW CITIES (17-19, `NL` 16 -> 19):** *Worm Hollow* (day, learn the nest), *Sink City* (dusk,
  barrage + burrowers + silos), *Titanfall* (night, BOSS: SUBTERRA TITAN). The level-select grid now
  shows all 19 + endless on one screen.
- **ENDLESS grew a nest too:** every even wave from wave 2 spawns worms, so the mode has a new threat
  curve instead of the same army forever.
- **CAMERA:** CAMD 46 -> 38, CAMH 14.5 -> 11, look point +1.8 m. The kaiju now fills the lower right with
  the street running past it instead of rooftops under it. Worms were added to the camera's obstacle list
  (`camObs`, kept out of `nearB` so the building sinker never touches them).
- **PLAZA:** paving-joint canvas texture with cracks and worn patches, plus a fountain, 10 bollards,
  4 lamp posts and 4 benches. The opening shot is a place now.
- **BARRAGE ZONES:** diagonal hazard-stripe hatch fill, a spinning reticle and a readable 3-2-1 countdown.
- **MUZZLE:** white ball -> thin expanding ring; the head stays readable while firing.

Verified with shot.mjs: start screen, level select (19 levels, 5 columns, no clipping), level 1 first
seconds, RUSH, SLAM, roar, FURY, plaza props, worm rearing and the titan, a 40 s autopilot run of level
17 (worms damaged the kaiju, 60 fps, no errors), endless + result card. **Zero console errors.**

## Still weak (round 19 starts here)
- **The worm's silhouette is still wrong.** It reads as a head on a stick: the body dives into the ground
  after ~4 segments, so from the chase camera you mostly see a maw. It needs an arcing neck (segments
  curving UP and over before they drop) and a visible tail thrashing on the rooftops.
- **Worms have no ground hole.** They rise out of nothing. A dark crater decal + a lip of thrown dirt at
  the burst point would sell it.
- **No counter-play telegraph on the slam.** The rear is 1.05 s with a red ring, but at street level you
  cannot tell whether the ring is under you. A shadow / danger cone would fix it.
- **The kaiju is still not a creature.** Head merges into the shoulders from the chase cam; needs a longer
  snout, a shoulder-to-hand line and a subtle inverted-hull outline.
- **Civilians are capsules, cars are boxes** (R13 carry-over) — the two most "prototype" things at street
  level. Civilians at least panic well now.
- **The near-field city is still too beige** on sunny levels; tall towers need a landmark material
  (glass curtain wall vs stone) so districts read apart.
- **No mid-run mutators in endless** (the nest is the only new thing) and **no touch/gamepad support**;
  skins are still colour swaps.
- **The vitals card** shows "RAGEFURY" colliding when the fury timer runs — the label needs its own slot.
