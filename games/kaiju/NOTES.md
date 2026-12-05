# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, hold **F** = ATOMIC BREATH, **Q** = ROAR. Flatten X% of the
city before the clock dies **and clear the level's BONUS GOALS**. 11 levels, 3 skies, 4 skins, stars +
best scores in localStorage, `#all` unlocks everything.

## Rounds 1-4 (kept, summarised)
- **R1** camera crane/orbit solver, camera-relative WASD, variable jump, slam dive, monster rig, trample +
  wobble/topple/rubble, leading enemy shots + global fire gate, HUD chips + minimap + threat arrows, pause.
- **R2** art direction: per-instance facade UV patch (128 px = one floor x one bay), podiums, roof caps, AC
  units, contact-shadow decals, camera safety net + menu hero camera, sky shader, asphalt + crosswalks,
  procedural hide, desaturated debris.
- **R3** ATOMIC BREATH (charge meter, beam cam), ROAR, artillery silos with ballistic shells, MECHA-GORILLA
  boss, 3 new levels + night sky, camera-in-wall fix, persistent rubble, compact level select.
- **R4** BONUS GOAL system (1-2 side goals per level, chips + rewards + PERFECT RAMPAGE), TRAMPLE RUSH dash,
  camera height/distance rework, UnrealBloom post-processing, emissive night windows + street lamps,
  killable gunships, adaptive score + ambience + heartbeat, levels 10 and 11, slow-mo, level-select grid.

## Round 5 (this round) — full playthrough polish
Reviewed with 20 shot.mjs passes: start, level select, pause, L1 flow via real buttons, L2/L3/L4/L5/L6/L7/
L9/L10/L11, WASD, rush, leap/slam, breath, roar, win, lose, restart.

### The 10 worst things found
1. **The camera lost the kaiju constantly.** The old solver only marched the sight line *outward* and then
   graded "crane over the roof" heuristics, so in dense districts (night L7, L10, L9) the monster stood
   behind a tower with its head cut off, or the camera ended up *inside* a roof slab looking at nothing.
2. **The beam camera pointed straight down the barrel** — the kaiju was a silhouette at the frame edge
   behind a white wedge (round 4's BCAND array was filled by code that had been deleted, so all six beam
   offsets were 0 = dead ahead).
3. **The bottom-left HUD was three half-overlapping stacks** (HP / rush / charge / roar) with the rush bar
   glued to the bottom edge and no container.
4. **The minimap was the whole city at once** — a field of unreadable white specks; you could not tell what
   was 30 m away from a tank 200 m away.
5. **Floating cash popups landed on top of the HUD** (over the TIME chip, over each other).
6. **Stars were meaningless**: a cheated/1-car win still showed ★★★ next to "GOALS 0/1", and the win panel
   was one long run-on sentence.
7. **Level select was unreadable**: 10 px meta text, three-line wrapped goals, no panel behind the cards.
8. **No settings anywhere** — bloom could not be turned off, sound only via the undocumented M key, screen
   shake could not be reduced.
9. **The menu hero shot could park behind a building** (a grey wall filled the right half of the start
   screen with the monster hidden).
10. **Levels 1-4 were mistuned**: a straight-line drive test made only ~2 buildings per 5 s, so the 17%
    target in 85 s was harsh for a first level; park trees were also indestructible props.

### What changed
- **Camera rewritten as a line-of-sight solver.** `segClear()` samples 8 points of the monster→camera
  segment against every nearby building box; three sight lines (head / chest / feet) are graded per
  candidate over 12 angles x 3 distances x 3 lifts. Fully clear beats everything; if nothing is clear the
  solver cranes to a high, close "on top of the monster" shot instead of hiding behind a wall. The discrete
  pick is re-rolled only every 0.22 s (the old per-frame pick oscillated between two options and the
  smoothed lift hovered at ~12 forever), the camera snaps instead of sliding through a wall, and the
  inside-a-building safety net now also corrects the *target* position. `window.DBG.probe()` reports the
  current pick, lift and blockers.
- **Beam cam fixed and broadside again** (BCAND refilled: ±0.38…1.2 rad off the firing side) and the frame
  point pulled 8 m forward, so kaiju + beam read in profile with the monster clearly in shot.
- **HUD consolidated into one vitals card** (HP, RUSH, ATOMIC CHARGE, ROAR) with a proper panel, padding and
  margins; nothing touches the screen edge any more.
- **Minimap is now a local tactical view**: ±105 m around the kaiju, player-locked with an N tick, edge fade,
  building slabs shaded by height, rubble in dark red, bigger enemy/silo/mech blips, goal ring.
- **Popups clamped** inside a safe rectangle (never over the top chips or the vitals card) and jittered so
  two kills do not print on top of each other.
- **Stars + end panels rebuilt.** Winning is 1★, all bonus goals (or a barely-scratched run) is 2★, speed is
  3★ — a cheated win with 0/1 goals no longer reads as a perfect run. Both panels now use a four-tile stat
  grid (destruction value / city flattened / best chain / time left) plus a ✔/✘ goal line, and the fail
  panel got the same treatment. `S.bestCombo` is tracked so the chain stat is the run's best, not the last.
- **Level select re-typeset**: 236 px cards with a dark panel, 15 px titles, 16 px stars, 12 px meta, short
  goal labels (TANK ×2 + SILO) and the best score on its own line.
- **Settings** (SOUND / BLOOM / SCREEN SHAKE) as toggle chips on the start screen *and* the pause screen,
  persisted in the save; M still toggles sound. `applyOpt()` is the single source of truth.
- **Menu hero camera** now weights a clear sight line 140x an angle preference, so the start screen no
  longer hides the monster behind a tower.
- **Park trees are destructible**: `knockTrees()` snaps trunk + leaf instances, throws leaves and dust and
  pays cash on trample and on slam impact — parks finally have something to break.
- **Difficulty curve**: L1 17%→14% / 95 s, L2 19%→17% / 95 s, L3 20%→18% / 100 s, L4 21%→20% / 105 s;
  night hemisphere light 0.42→0.58 so the streets read at night.

Verified: fresh (non-`#all`) flow start → select → play → pause → win/lose → restart, all 11 levels load,
zero console errors, 60 fps reported on the heaviest levels.

## Still weak (next round starts here)
- **The mech is still a straight-line AI** with one stomp and no second phase or weak point; the boss bar
  also sits under the "MECHA-GORILLA INBOUND!" banner and the mech itself is off-screen when it spawns —
  no camera bias or arrow toward the objective.
- **Camera can still end up in the "1 hit" case**: if the kaiju is boxed by tall towers the solver now
  cranes high, but the shot is top-down and loses the street-level feel. No objective-framing logic at all.
- **No pedestrians**; cars still respawn instantly; only trees were made destructible this round.
- **Goals are static**: no procedural goal, no goal-rush timer, no combo between goals.
- **No difficulty selection / no assist**, and no touch or gamepad support.
- **Audio is functional but flat**: no music variation per sky, no distinct silo/heli motifs.
- **Beam still washes out the frame** (additive glow + bloom) — a narrower core with a hotter edge would
  read better than the current white wedge.
- **Score inflation**: chain multipliers make five buildings worth $1200; the numbers no longer mean much.
