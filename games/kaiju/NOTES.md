# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, **F** = ATOMIC BREATH, **Q** = ROAR, **E** = FURY.
Flatten X% of the city before the clock dies **and clear the level's BONUS GOALS**. 19 levels, 3 skies,
civilians to panic, war blimps, barrage zones, subterra worms + the SUBTERRA TITAN boss,
**MUTATORS** (R19), 4 skins, 3 difficulties, stars + best scores,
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
- **R16** bugs/camera/feel: `shopMesh`/`awnMesh` were missing from `needsUpdate` (floating "sticky
  notes"); ONE low spring arm; opaque blue laser; `sinkSet` so sinking blocks finish; ENDLESS made winnable.
- **R17** art direction: per-sky `PALETTES`, neutral value ramp for glass, rim/back light, scale-pattern
  hide, chunky crest, unlit tinted clouds, instrument-frame minimap.
- **R18** content: SUBTERRA WORMS (burrow -> rear -> slam -> sink), the SUBTERRA TITAN boss, cities
  17-19, worms in endless, paved spawn plaza, hazard-hatched barrage zones, ring muzzle.

## Round 19 (this round) — THE GAME FINALLY LOOKS LIKE A KAIJU GAME
### The 10 worst things I saw this round
1. **The camera was still a survey plane.** `DBG.st()` on a 40 s autopilot run of level 18 reported
   **camY 26-29 m** every frame, looking down at rooftops. Two rounds of "lower it" notes had not
   fixed it, because the LOOK point was 15.4 m up and the arm added 11 m on top of that.
2. **You could never see the monster.** Chasing from directly behind put the back of the skull in
   the middle of the frame. The hero of the game — its head, jaw, arms — was off screen 95% of the time.
3. **On dusk and night the kaiju was a black cut-out.** The sun sat behind it, `fill` was a purple
   0.42 rim, and the only object you stare at rendered as a silhouette blob.
4. **ATOMIC BREATH was locked for the first 30 seconds.** Charge started at 0 and the threshold is
   12, so the signature attack was simply not available in level 1 — every level opened with the
   same four buttons.
5. **Nineteen levels were one sentence.** "Flatten X%, kill N of something." The only new ideas were
   new nouns; no level changed a RULE.
6. **ENDLESS had no mid-run variety** beyond the R18 worms — the same army forever, no reason to
   read the HUD.
7. **ROAR was two thin rings and a text popup.** It cost 13 seconds of cooldown and looked like nothing.
8. **Dying felt identical to playing.** Below 15 hp the only warning was a thin bar in the corner;
   the screen never changed.
9. **Big centre-screen banners covered the action.** "RAMPAGE FULL — PRESS E FOR FURY" was a 38 px
   slab across the middle of the frame at the exact moment you needed to see the street.
10. **The level-select grid gave no reason to pick a level** — no twist, no risk, nothing to chase.

### What changed
- **CAMERA rebuilt for real.** `CAMH 11 -> 7.0`, `CAMD 38 -> 43`, look point `15.4 -> 12.6`. Measured
  camY is now **19.4-21 m** — chest height, an 11 degree downward tilt, towers looming instead of
  rooftops below. PLUS a **three-quarter bias**: the arm rides 34 deg off the tail line and breathes
  slowly between 24 and 52 (`SIDE/SIDEW/SIDEF`, `sideSgn` with hysteresis so it never snaps through
  the back). You now see the jaw in profile, both arms in silhouette, the tail arc, and the target
  still dead ahead.
- **NEW SYSTEM: MUTATORS** (`MUTS`, `MOD`, `applyMut`, `scaleArmyHp`, `rollMut`). Six rule changes —
  BLITZ (30% less time, double pay), IRON ARMY (1.75x hp, 1.35x damage, 1.7x pay), SKY SWARM (+3
  gunships, softer armour), JACKPOT (2.2x pay), THE NEST STIRS (worms surface at 6 s), BARRAGE STORM.
  Ten campaign cities now carry one permanently, the level-select card shows it (`⚡ SKY SWARM`), and
  it appears in play as an orange HUD chip with a banner.
- **ENDLESS got a mutator director**: every third wave (3, 6, 9...) rolls a new mutator, replaces the
  old one, wipes and re-shows the HUD chip, and fires an alarm. The mode now has a readable, changing
  rule set instead of "the same army forever".
- **ATOMIC BREATH starts at 34%** (`clearEntities`) — the signature move is usable in the first ten
  seconds of every level.
- **NEW HERO LIGHT** (`heroLight`): a soft cool point light that rides over the monster's camera-side
  shoulder every frame. The kaiju is readable at dusk, at night and with the sun behind it.
- **ROAR is now a physical event**: hit-stop 0.16, shake 1.5, an 11-degree lens punch (`P.roarPunch`
  feeds the FOV), three shockwaves out to 74 m, 60 dust particles + an 18-particle radial street
  blast, every civilian within 38 m bowled over, debris lifted off nearby roofs, damage radius 26 -> 34.
- **CRITICAL HEALTH read** (`#lowhp`): below 34 hp the whole frame breathes red at 7.5 Hz, a
  "CRITICAL — BREAK AWAY" pill appears and a heartbeat thump runs at 0.86 s.
- **HUD**: `#msg` 38 px @31% -> 29 px @22% — banners no longer sit on top of the fight.

Verified with shot.mjs: start screen, level select (mutator badges), level 1 at street level, RUSH,
ATOMIC BREATH, ROAR, FURY, level 5 IRON ARMY, level 12 BARRAGE STORM on autopilot (60 fps), critical
health, endless wave 1, the fail card. **Zero console errors.**

## Still weak (round 20 starts here)
- **The three-quarter bias is a constant, not a shot.** The arm holds one side forever, so long runs
  still feel like one repeated angle. It wants a slow deliberate orbit that swings round during a
  lull (and snaps to broadside on a slam), plus a real **hit cam** on a big collapse.
- **The kaiju is still not a creature.** The head reads now, but the torso is a stack of rounded boxes,
  the belly plate is a cream bib, and the dorsal fins are flat purple plates that read as a collar.
  It needs a proper neck curve, a longer snout, hands that read at distance and an inverted-hull outline.
- **Civilians are capsules, cars are boxes** (R13 carry-over) — the two most "prototype" things left
  at street level.
- **Worms still have no ground hole** and **no counter-play telegraph** on the slam (R18 carry-over):
  a dark crater decal + dirt lip at the burst, and a danger cone / shadow under the reared head.
- **Mutators are not yet *fun*, only fair.** They change numbers; none of them hands you a toy
  (free breath, infinite rush, a golden worm that drops a bonus city). Two or three of those would
  make a run something to chase.
- **No unlocks beyond stars + 4 skins.** No rank/title, no endless medals per wave bracket, no
  challenge run ("clear level 12 with no FURY").
- **The near-field city is still beige on sunny levels**; districts do not read apart.
- **No touch/gamepad support.**
- **The end card hero shot clips the kaiju's head** at the top of the frame.
- **Sound is motif-rich but sparse on success**: a chain of 10 collapses plays the same two-note blip.
