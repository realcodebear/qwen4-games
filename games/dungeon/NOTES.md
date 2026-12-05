# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash, Shift/RMB dash-roll with i-frames. Clear 3 WAVES -> portal opens -> ride it down.
**16 hand-built depths** + Endless, 6 biome palettes, hazard terrain, an unlit-depth mode,
a between-depth boon draft, a relic altar, score + best-per-depth, stars, localStorage.
`#all` = all unlocked, `#lvlN` jumps straight to a depth.

## Earlier rounds (compressed)
- **R0-R1** skeleton (menu/select/play/win/lose, pooled particles, WebAudio, endless), floor+wall
  texture, camera rebuild, sword-trail shader, telegraph rings, pause, combo, physical coins.
- **R2 (art)** warm/cool rig with real brazier lights, colour-grade ShaderPass (**must run BEFORE
  bloom** or the frame renders ~50% too dark), rebuilt hero and foes, contact shadows, gilded HUD.
- **R3 (content)** 12 depths, 6 biomes with their own palettes and props, 4 new foes, relic altar
  with 10 permanent relics, boss dais set piece.
- **R4 (fun)** boon draft after every depth, spike traps + lava pools, full sound design + crypt
  ambience, tighter camera, boss phase two, per-family death VFX, second wind.
- **R5 (polish)** fixed the stuck rune circle, brighter menu, iron-grate traps, de-saturated biomes,
  restyled the dash meter, legible locked cards, framed boss bar.
- **R6 (feel)** ring-discipline AI (only 1-3 foes close in, the rest orbit), hero rebuild v1,
  tighter/snappier camera, spawn waves, combat cadence.
- **R7 (art)** killed every placeholder look: the floor re-relieved, a real S-curve grade, hero
  rebuilt (capelet, crest, own key light), the 7-metre gold rune replaced by a pooled `flash()`,
  architecture pulled two stops down.
- **R8 (content)** BULWARK (frontal slashes BLOCKED, wall-bash = 1.7s stun, flank for 2.5x),
  SPLITTER, BONEWRIGHT (kites, raises 3 skeletons), THE GRINDER, UNLIT DEPTHS, depths 13-16,
  a teaching line for every new idea.
- **R9 (fun)** WAVES (every depth is 3 companies), score + best-per-depth, a real economy, a
  difficulty curve that is not flat, chain payouts, a wider camera, tamer bloom, magma under
  crust, an audio bus with a generated stone-chamber reverb, a tell on the bone mill.
- **R10 (art/length)** camera pitch 52->44 deg and the lens pulled in, the hero rebuilt against a
  written silhouette test (bright steel top, angular pauldrons, oxblood only as the cape behind),
  the unlit depth given a real moonshaft + drained floor, afterimages thinned, every depth made
  3 waves with a 3.1x roster on 1-2, score re-weighted toward the fight, HUD plaque positions.

## Round 11 — CAMERA, CONTROLS AND THE FIRST TEN SECONDS
Shot the whole flow again (menu, select, depth 1/3/8/16, corners via `DBG.tp`, the death beat,
the win panel) and measured the frame with a new `DBG.cam()` that reports the aim point, the lens
distance and the knight's NDC position. Everything below was found in a PNG or in that readout.

### The 10 worst problems I saw
1. **THE FRAME WAS ONE THIRD EMPTY FLOOR.** Base distance 10.4 at fov 50 with the aim point a full
   2.0 m in front of the knight put him at ~72% down the screen. He was a 70px speck in a room
   that was mostly bare stone.
2. **THE HERO WAS NEVER ACTUALLY CENTRED — THE SOLVER DID NOT EXIST YET.** The aim point was
   clamped to the room and nothing checked where he landed. Fight in a corner and he slid into it.
3. **FOES STILL LEFT THE FRAME.** The widening was driven by the AVERAGE foe position; a pack
   hugging one wall diluted it to nothing.
4. **THE OPENING WAVE SPAWNED BEHIND YOU.** `spawnWaveFoes` scattered the first company anywhere in
   the far half at least 7.5 m away — the depth started with three seconds of nobody doing
   anything, and the first shot of the round had two slimes at the top edge and one off-frame.
5. **A SLASH AND A WHIFF LOOKED IDENTICAL.** The crescent peaked at 0.42 opacity and died in
   0.20 s. There was no wake, no light on the stone, nothing that said "that connected".
6. **KILLS STAMPED HARD-EDGED GREY ELLIPSES ON THE FLOOR.** A CircleGeometry decal with a flat
   colour reads at play scale as a dirty smudge — the ugliest thing in the game.
7. **DYING WAS AN INSTANT PANEL.** `loseLevel()` fired on the same frame as the killing blow: no
   beat, no slow motion, and the "YOU FELL" banner came in the same celebratory gold as "WAVE 2".
8. **THE DASH GAUGE READ AS A BROWSER LOADING BAR**, and the dash being back was only knowable by
   looking away from the fight at the corner of the screen.
9. **ONE HEART LEFT WAS A SINGLE DARK PIPE IN THE CORNER.** Nothing on screen told you you were
   about to lose.
10. **"W1/3 · CLEAVE 3/3"** — a ratio of nothing. And in a far corner a pillar cap rendered as a
    black slab across the middle of the frame with the fight hidden behind it.

### What I changed
- **CAMERA, rewritten around a screen-space solver.** Base distance 10.4 -> **8.85**, fov 50 ->
  **47**. The aim point is now chosen by measuring where the knight lands in NDC and pulling the
  aim point back until he sits inside a box (|x| < 0.26, y between -0.46 and -0.04, target -0.235)
  using two numerical derivatives of the projection; the room clamp only wins when he is truly
  against a wall. Verified: open floor NDC (0.06,-0.23), left corner (-0.20,-0.24). **The solver
  was dead on arrival the first time** — `_heroNDC` returns a shared vector, so all three samples
  were the same object and both derivatives came out zero. Copied out now.
- **Widening is driven by the FARTHEST live foe**, and the aim point is pulled 55/45 toward the
  pack/farthest-foe midpoint instead of the plain average.
- **THE OPENING COMPANY ARRIVES IN FRONT.** `spawnWaveFoes(...,opening)` places wave 1 in a
  ±0.34..1.05 rad arc 5.2-8.0 m ahead of the knight (spawn rings and all), so the first foe is on
  screen and closing inside the first second. A fov punch opens the depth.
- **THE SLASH HAS A VOICE.** Crescent 0.80-3.05 at a 1.95 rad sweep, peak opacity 0.55 with a
  `pow(k,0.7)` falloff over 0.26 s, thrown at chest height; every swing kicks a wake of dust and
  cold sparks along the arc it cut; the step-in lunge went 5.8 -> 7.0; every blow lands a warm
  `flash()` on the stone under it.
- **DECALS ARE STAINS NOW** — a soft, irregular canvas texture instead of a hard circle.
- **THE DEATH BEAT.** `beginDeath()` drops the world to 0.30 speed, pushes the lens in 2.6 m, tips
  the knight over and lets him sink, and only then raises the panel. `damagePlayer` is inert while
  it plays. "YOU FELL" is red.
- **HUD.** The dash gauge is a notched four-cell rune meter that lights cold-blue when it is back,
  and the knight's own ring flashes cyan the instant the roll is available. A pulsing red vignette
  while you are on the last heart. The objective line now says "WAVE 1 OF 3 · 3 FOES LEFT".
- **OCCLUDERS.** Every pillar owns its materials and fades out when it stands on the line of sight
  to the knight OR comes within 5.5 m of the lens. The far-corner frame went from "black slab over
  the fight" to "knight visible, wall behind him".
- Reach arc is always faintly drawn and brightens when the swing would connect; the cursor ring is
  1.15 m at 0.55/0.26 opacity. `DBG.cam()` and `DBG.die()` added for testing.

Verified headlessly: menu, select, depths 1 / 3 / 8 / 16, all four corners, the death beat, the
win panel, an end-to-end autoplay. **Zero console errors, 60 fps.**

## What is still weak (honest, for round 12)
- **THE FAR CORNERS ARE STILL THE WORST FRAME IN THE GAME.** The solver is correct but the room
  clamp caps it: at (-10,-7) the knight ends up at NDC y ~0.00 (centre of frame, half the screen
  empty floor below him) and the side wall fills the left third. It is readable now, not good.
  The real fix is architectural — a smaller arena, or walls that do not block a 44-degree lens.
- **THE HERO'S LOWER BODY IS STILL A DARK BLUE BARREL** from this camera: the oxblood tabard and
  the cape read as one red mass under the steel. The helm and shoulders are good; the waist is not.
- **THE FLOOR STILL WASHES TO ONE HUE** in the ember and void biomes (round 10 note, unfixed).
- **WAVES 2 AND 3 STILL SPAWN FROM THE FAR HALF ONLY.** No pincer, no corridor push, nothing that
  arrives around you.
- **NO TOUCH OR GAMEPAD SUPPORT, NO DIFFICULTY OPTIONS.**
- **THE DEATH BEAT IS 0.95 s OF NOTHING HAPPENING.** It lands, but the foes freeze-frame around
  him; a last desperate swing or a slow zoom onto the killer would sell it.
- **The hit flash in the dark depths is still a white star** (round 10 note) — I added MORE light
  on hit, so depth 16 may now be worse. Check it.
- **Nobody has played 16 depths in a row.** Every length number here is still a bot's floor.
