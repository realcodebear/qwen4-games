# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (BULLSEYE = dead centre = 3x, PERFECT = 2x, 5 perfect in a row = free OVERDRIVE),
BURN the jet pack for 2x points, ride AIR DASH pads, grab coins, dodge crows / storms / whirlwinds /
drones / lasers / SLAM GATES, pop the chute, stick the bullseye on the beacon pad.
18 drops + SKY RUN + CHAIN. 6 BIOMES. Every drop also carries 2-3 live BONUS OBJECTIVES.
1-3 stars + S/A/B/C rank + GOLD/SILVER/BRONZE medal, 4 suits, endless top-3 leaderboard,
`#all` unlocks all (`#slam` also forces shutter gates).

## Round 16 — focus: BUGS, CONTROLS, CAMERA, GAME FEEL. The drop was a screensaver; it is a dive now.

### The 10 worst problems I could see this round (12 screenshots: menu -> select -> first 10 s ->
### mid-drop -> finale -> WIN panel -> the MISS-BUDGET FAIL panel, which had not been seen for 2 rounds)
1. **THE FALL WAS GLACIAL: 15 m/s over a 1050 m column = 70 s and a gate every 2.0 s.** Measured.
   Nothing in the first ten seconds said "rocket-kid freefall". Rounds 10 and 14 kept LENGTHENING
   the drops to satisfy "1-3 minutes" and the pacing died doing it.
2. **THE FLOATS WERE GREY SMOES.** They faded over the whole 0.75 s with a plain transition, so for
   most of their life they were a 30 % opacity navy plate over a bright sky: "BULLSEYE! +6,000 x10"
   and "LAST MISS!" were unreadable in every frame they appeared in (round 15 "fixed" this and did
   not — it moved the colours, not the opacity curve). They also spawned ON the hero.
3. **THE FAR GROUND WAS A BLURRY WATERCOLOUR — AND THE CAUSE WAS FOG MATHS.** fog.near was
   `altH*.6` while the ground directly under the player is exactly `altH` away, so at 1000 m the
   field under your feet was already 28 % washed with haze and everything within a kilometre was
   40-60 % washed. Thirteen rounds of notes photographed this and blamed the texture, the tiles and
   anisotropy. It was the near plane.
4. **A GRID OF PALE SQUARES ACROSS THE FAR FIELDS (the "checkerboard" in every frame).** Real bug:
   camera near=1 against far=13000 throws away the depth buffer's precision at the distances this
   game plays at, so the ground plane and the macro sheet 0.4 m above it Z-FIGHTED.
5. **THE HORIZON WAS A PALE GREY SMEAR** (rounds 14 AND 15 both flagged it, nobody found the mesh):
   the ridge ranges are 150-470 m tall at 5-11 km, i.e. a 1.5-degree wavy strip, and their crest
   colour sits within a few percent of the fog colour — so they rendered as torn paper, not hills.
6. **THERE WAS NO AIM RETICLE.** The whole control scheme is "point at the gate and fly at it" and
   for sixteen rounds nothing on screen showed where you were pointing. You guessed.
7. **A PLAYER WHO HAS NOT MOVED THE MOUSE YET FALLS STRAIGHT DOWN.** `mouse.has` is false until the
   first mousemove, the aim point defaults to the player's own position, and the first three gates
   are missed before you touch anything (also every touch player).
8. **THE SCARF WAS A PALE PLUME STANDING ON THE HERO'S HELMET** (y term 1.5 against 0.075 lateral):
   a 6 m blob that read as a hat/halo in every review frame.
9. **THE FINALE CLIPPED THE HERO.** aimY sank by `py*.45` capped at 36 — at 58 m that is 26 m below
   him with the lens 11 m above, so the canopy was cut by the top HUD on the way in.
10. **THE FAIL CINEMATIC WAS A TOP-DOWN MAP OF TREES.** The tumble drops the hero at up to 70 m/s
    while the camera lerped at 4.5/s, so the lens was left 200 m above him and he was a speck
    behind the result card.

### What I changed
- **PACING REWRITE.** Every level's `fall` is multiplied by 1.42 (15 -> 21, 26 -> 37). Column
  lengths, gate counts and the 27 m gate gap are untouched, so a drop is now ~40 s (38 s measured
  by the follow bot) with a gate every 1.25 s. Lateral budget followed it: 31 -> 34 m/s (43 boosting)
  and the velocity lerp went 9/s -> 12/s, which is most of what "responsive" means here. The gate
  assist window is measured in seconds now (`dy<42`, was 30 m) because a fixed metre window shrank
  when the fall sped up.
- **AIM RETICLE + TETHER.** A camera-facing pip (ring + dot + 4 ticks) sitting exactly on the aim
  point at the target gate's altitude, with a faint tether back to the hero. It turns cyan and
  swells when the aim point is inside the next hoop. Controls are now visible.
- **DEFAULT AIM = NEXT GATE** when the mouse has not moved yet.
- **FOG NEAR = altH*.98** (never in front of the ground under you), far = near+1500. The field
  directly below is crisp, the distance still dissolves.
- **CAMERA near 1 -> 5**, macro sheet lifted 0.4 -> 1.6 m. The checkerboard is gone.
- **RANGES: 2.2x taller and lerped 36 % toward 0x27455c** at both bake sites (ridgeRing and
  applyBiome). They read as mountains now.
- **FLOATS: a keyframe animation** (pop in, HOLD at full opacity through 62 % of the life, then lift
  and fade) and floats are pushed 150 px down out of the middle band where the hero is.
- **MISS FEEDBACK**: a miss now costs a camera kick, a red rim flash and 8 grey shards off the hoop.
  It used to be a low blip and a grey ring — you could miss three in a row and see nothing.
- **THE DROP OPENS WITH A LAUNCH**: jet-wash burst, shockwave, trauma .55, a whoosh, and the title
  card shortened 1.5 s -> 1.05 s so the first gate is on screen immediately.
- **SPEED FEEL**: the rig pulls back with fall speed (+0-5.5 m) and the lens opens with it (+0-9 deg
  FOV). SCARF now trails back at ~40 degrees and is 3.5 m long instead of standing up 6 m.
- **FINALE RIG (round 3 of trying)**: sink is `py*.30` capped at 13 m, chute rig 31 m back / 12.5 m
  up. From 200 m to the grass the hero keeps the same place in frame, the whole canopy is in shot
  and the pad sits under him with the bullseye reticle.
- **FAIL CINEMATIC**: the vertical axis tracks the tumbling hero at 16/s instead of 4.5/s.
- **MENU BACKDROP**: the camera was looking UP the column at the zenith (flat dark navy — "the menu
  is dusk, the game is day" for three rounds). It now looks slightly DOWN across the fields.
- **WIN/LOSE SHOT**: r 31 -> 23, h 13 -> 9, subject pushed 7.5 units clear of the card, beacon
  halos 7 m -> 3.6 m. The hero is now a readable character in the last image of the game.

### Still weak (start the next round here)
- **THE MID-FIELD GROUND IS STILL SOFT.** Much better (the fog fix) but the parcels are still
  watercolour at 400-900 m: the 2048 texture over a 1800 m tile is ~1.1 m/texel and the 512 px
  macro sheet is 8.8 m/texel. A 4096 field texture (or a smaller GROUND_SIZE with the same repeat)
  is the next real step. It costs generation time — measure it.
- **THE ASSIST MIGHT NOW BE TOO STRONG.** The follow bot took drop 1 to 31/34 (91 %) with 25
  bullseyes. That is a bot that tracks gates perfectly, but round 9's worry (deep skill on
  autopilot forever) may be back after the speed change. MEASURE it on a mid and a late drop.
- **NO TOUCH / NARROW-VIEWPORT PASS**, ever. The reticle helps touch players but nothing is tested.
- **NO AUDIO VERIFICATION AT ALL** (16 rounds; headless Chrome cannot hear it).
- **SKY RUN and CHAIN have never been seen end to end** with any of this round's code.
- **THE CROWS / STORMS / DRONES / LASERS ARE UNCHANGED AND UNREVIEWED** this round — the fall is
  42 % faster, so every hazard's reaction window shrank by 30 %. Nobody has looked at drop 3+.
- **THE PAD HAS A DARK BROWN LOZENGE ON IT** in some finale frames (a prop intersecting the pad?).
- **OBJECTIVE THRESHOLDS ARE STILL GUESSES** (formulas, never measured).
- **THE MENU KEY ART IS STILL ABSTRACT** (rings, a coin, a pad) and the card has ~90 px of dead
  space under the buttons.
- **THE CHUTE CANOPY IS STILL A BEACH-BALL STRIPE** at close range in the finale.

Old rounds, still true: `shock()` is camera-facing and must NOT be used for anything on the ground
(use `dustRing`); the bloom composer is wired up but deliberately OFF (white smear); keep
`window.__dbg()` (the follow bot needs `nscr`, `pad`, `chute`, `ended`); there are two `.float` CSS
rules and the SECOND one wins; the OFF-LINE warning must stay driven by the aim point and must not
fire before the 1.6 s grace; the level cards need `#lvcards .lv` nth-child, not hard-coded pixels.
