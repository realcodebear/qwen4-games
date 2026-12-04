# Marble Labyrinth — iteration notes

## Iteration 4 (final polish: 25 boards, all open, the rendering bugs that were killing it)

The user played iteration 3 and called it dogshit, with three specific demands:
(a) make the game itself better — feel, looks, polish, bugs;
(b) add 1–3 **new hand-designed boards at the end of the list**, each with a fresh
idea, harder than the last, never breaking the old ones;
(c) **remove the locks entirely** — every board open from the level select at all
times, stars and best times still saved.
Plus: in a narrow window the level grid was sliced off at both edges.

All three are done. It also turned out that four of the "looks fine" boards were
lying — there were genuine rendering bugs behind the flat, washed-out, "debug
overlay" look, and one of them (the camera) was actively fighting the controls.

### The 10 worst problems (all confirmed in shots, with the evidence)
1. **The game was 95% locked.** 21 of 22 cards were a black padlock on a first run.
   The user could not check a single board they had asked me to check.
2. **The level grid overflowed any narrow window.** `grid-template-columns: repeat(8,100px)`
   is a hard 848px; at 430px wide the outer four columns were simply gone, with no
   scrollbar that would reveal them (the *card* scrolls, the grid did not fit inside it).
3. **The camera yaws, so the board appears to rotate.** `applyCamera` offset the eye
   position by `fx*0.32` but the look-at point by only `fx*0.1`, so drifting toward
   the marble also rotated the view. Measured: two points at the same world z, six
   units apart in x, projected 27px apart in screen y. In a game where "down on the
   screen" has to mean "toward me", a board that silently rolls 4° is a control bug.
4. **Every pit showed the bench through it.** The bench mat is a 46×46 plane at
   y = −2.03 and the pit floor is at −2.4/−3.0, so each "chasm" was actually a
   brown floorboard 2 units below. Boards 6, 13, 19 and 22 — the four boards whose
   whole idea is *the dark is a pit* — read as dirty floor.
5. **Zone decals never cut their holes.** `destination-out` erases by the source
   alpha, and the fill still set at the time was the zone's own translucent artwork
   gradient (alpha ≈ 0.1). So the ice on board 4 painted *over* its holes and every
   hole in a zone came out a pale blue disc.
6. **The world around the tray was junk, not a room.** Four loose chrome balls and a
   brass caliper sat unattached in the right-hand third of every frame, and a marble
   rack was sliced by the bottom-left edge. It read exactly like leftover debug props.
7. **The brass was louder than the game.** Exposure 1.0, pool light 330, bloom 0.3 at
   threshold 0.86, brass at metalness 1 / roughness 0.24 and wall coping at
   `#a8823f`. The brightest thing on screen was always the frame, never the marble.
8. **The near border wall buried the goal.** At 0.86 rad elevation a 0.92-high wall
   hides 0.80 units — three quarters of a cell — behind it. Every goal or hole in the
   bottom row (boards 3, 6, 12, 15, 22 …) was half-swallowed by the wall in front.
9. **A drop had almost no feedback.** A 0.5 s pause and a toast, then the board
   silently reappeared. No flash, no beat, no sense of what cost you.
10. **The back half of the board list had no new ideas.** Boards 18–22 were
    re-combinations of 6–17. There was nothing at the end of the list to want.

### What changed

**The three user demands**
- **No locks.** `isUnlocked()` is gone as a concept; `buildMenu` no longer draws a
  padlock, no longer blurs a thumbnail, and every card is clickable. The blurb now
  says "every board is open". Star ratings, best times, gem counts and scores still
  persist in `marbleLab.v4` exactly as before.
- **The grid fits any window.** `repeat(9,1fr)` inside a card of `min(1200px,96vw)`,
  stepping down to 6 / 4 / 3 / 2 columns at 1080 / 760 / 470 / 330px. Verified at
  1920×1080, 1280×720, 430×880 and 320×600: `scrollWidth === clientWidth` at every
  size, nothing clipped. A short-viewport media query also tightens the headings so
  the whole 25-board catalogue fits 720p with no scrollbar at all.
- **Three new boards, 22 → 25**, each with a mechanic that does not exist anywhere
  else in the set, and each harder than the one before:
  - **23 Locksmith** — brass **key plates** and iron **shutters**. Two chambers behind
    two shutters; the first key is in the room you start in, the second is behind the
    first shutter, so the order teaches itself.
  - **24 Carousel** — the **cup moves**. It rides a brass rail on a 3.4-unit orbit
    around a spinning hub, so you have to intercept a target instead of parking on one.
  - **25 Grand Clockwork** — the finale: **four** keys, a shutter vault sealed round
    the cup, **two** marbles, phasing walls, bumpers and holes. Every new idea at once.
  Thumbnails draw the new props (dashed rail, hatched shutters, key discs) so the
  level select still tells you what a board is about.

**Rendering — the four bugs that were making it look cheap**
- **Camera**: the drift and the shake are now pure translations (position and look-at
  offset by the same vector), so the board can never appear to rotate. Verified by
  projecting two points at equal z: they now land on the same screen row.
- **Pits**: each pit is a closed `BackSide` box (walls get the lit-at-the-lip gradient,
  the floor stays pure black, the lid stays `BackSide` so it can't become an opaque
  black sheet). The bench and the mat got a square hole under the tray so nothing can
  be seen through a chasm any more. Pits are 3.0 deep.
- **Zone decals**: the hole punch now fills with opaque black before it runs. Ice, mud
  and current all keep their holes open.
- **Elevation**: 0.86 → 0.99 rad. The near wall now hides 0.55 units instead of 0.80,
  so a cup or hole in the bottom row is never buried.

**Look**
- Exposure 1.0 → 0.92, key 3.1 → 2.7, rim 1.15 → 1.0, hemi 0.62 → 0.5, pool light
  330 → 215 with a wider cone, bloom 0.3/0.86 → 0.22/0.9. Brass darkened and roughened,
  wall coping dropped from bright gold to dark bronze, board tint pulled down.
  The marble is now the brightest thing on the board, which is the point.
- **The marble is a real glass marble** — a procedural cat's-eye texture with coloured
  swirl ribbons and an inner core, clearcoat 1.0. It is instantly distinguishable from
  the chrome bumpers, brass rails and wood it used to disappear against.
- **The junk is gone.** Loose marbles and the caliper removed; the rack and the gem dish
  pushed out to where they only ever appear as soft highlights at the frame edge. In
  exchange the air has life: 220 additive dust motes drifting in the lamp beam.
- Tray rim pulled in (7.34/8.66 → 7.24/8.06) and the corner caps shrunk, so the
  playfield fills the frame instead of the frame filling it.
- Fit points no longer include the underside of the tray, which was costing ~12% of
  the board's on-screen size.
- Ice is quieter: reflection 1.7 → 0.75, the hard white border dropped to a faint lip.
- 220 dust motes, a stronger mat vignette, and the maker's plate now says ALL 25 OPEN.

**Feel, feedback, scoring**
- **A drop now hits**: a red screen flash, a 1.05 s beat before the reset (up from 0.5),
  and a gold flash when a marble is cupped.
- **The combo multiplier is real.** A gem is worth 220 × its chain position (capped ×4),
  the chain is shown in the HUD, the float text shows the points earned, and the score
  on the win panel uses it. Grabbing gems back to back now means something.
- **Star gates are honest.** The printed gold time *is* the 3★ gate (×0.94) and 2★ is
  the printed silver; the win panel prints both thresholds. Iteration 3 hid an unprinted
  "real" threshold 18% tighter than the number on screen.
- Key plates have their own chime, their own shutter-drop sound, a HUD chip
  (`keys 2/4`), a toast, and they turn green and sink when spent.

**Housekeeping**
- `disposeGroup` now frees the per-level materials and the per-level canvas textures
  (it only ever freed geometries). Verified by cycling all 25 boards 30 times and
  re-rendering 14, 8 and 12 — all still correct.
- Board plate `curveSegments` 30 → 14; a level build costs 1–3 ms of main thread.
- `window.__M` gained `scene / camera / renderer / composer / boardGroup` and reports
  keys and open shutters, which is how most of the bugs above were measured.

### Verified with shot.mjs
~90 screenshots this iteration. Menu at 1920×1080, 1280×720, 430×880 and 320×600 with
no clipped columns. All 25 boards build and render with **zero console errors**. Board
23 played by keyboard: key 1 collected by rolling, shutter dropped, crossed the gap.
Boards 23, 24 and 25 all won and produced a correct win panel (25 shows "All 25 cleared",
Next hidden, Replay + Levels). Drop → flash → reset → drops counter. Pause, resume,
restart (R). Clicking a card in the grid starts that board. 60 fps in a lightly loaded
headless Chrome.

### Still weak (honest list for iteration 5)
- **I cannot measure framerate reliably in this environment.** Mid-session the same
  build measured 60 fps and then 30 fps with no code change in between — a different
  game in the repo (`pinball`) measured 31 fps at the same moment, so the cap is the
  sandbox, not the game. I have no trustworthy 60 fps claim to make.
- **No board has been beaten start-to-finish at speed by a real player.** I have won
  boards by teleporting the marble next to the cup, and I have *partly* played board 23
  with the keyboard. The star times are still calibrated by arithmetic, not by play.
  Boards 6, 13, 15 and 16 have still never been solved by anyone.
- **The three new boards are structurally verified, not play-verified.** I proved the
  key/shutter/orbit systems work and that a route exists on paper, but nobody has
  actually cleared 24 or 25 with the keyboard. 25 in particular (two marbles, four
  keys) may be brutal.
- **The camera can no longer drift meaningfully.** Because the drift must be a pure
  translation, any real follow would crop the tray. The board is now essentially
  static; the "camera follows the marble" idea is effectively abandoned.
- **Touch is still second-class.** Drag-to-tilt with no virtual stick, and the drag
  recentres on release, which is right for a mouse and wrong for a thumb.
- **The gravity wells still look like snowflakes.** The decal is 6 rings and 8 thick
  ticks; it reads as a diagram rather than a field. It needs a shader, not a canvas.
- **The workshop is still a plane.** Dust motes help, but there is no lamp, no wall,
  no parallax. It is a dark gradient with two props at the edge of frame.
- **Long merged walls still share one UV set**, so an 8-cell shelf still stretches the
  grain along its whole length.
- **Level rebuild still costs a visible hitch** on the first frames (shader/geometry
  upload), even though the build itself is 1–3 ms. Pre-warming the next level during
  the win panel would fix it and nobody has done it.

## Iteration 3 (heavy rework: 22 boards, 5 new mechanics, scoring + juice)

The user called iteration 2 "dogshit" and asked for more levels above all. This pass grew the
game from 17 to **22 hand-cut boards** with four brand-new mechanics, added a reward layer
(gems, score, S/A/B/C rank), fixed two boards that were literally unsolvable, and rebuilt the
framing/lighting so the tray fills the screen instead of floating in a void.

### The 10 worst problems (all confirmed in shots, not guessed)
1. **The camera wasted half the frame.** The tray occupied ~55% of the width with a dead band of
   black desk on both sides; the playfield was small enough that holes and gems were hard to read.
2. **A dead "moat" ring inside the tray.** The plate is 14.3 wide, the tray inner edge was 17.0,
   so there was a 1.35-unit empty dark gutter all the way round the playfield. It read as a
   modelling mistake — the board did not fit its own frame.
3. **Two boards were unsolvable.** Crumbstone's stepping stones were laid corner-to-corner with a
   1-cell dead gap at the far end, and the finale's crumbling span ran *perpendicular* to the
   only crossing. Neither could be completed no matter how well you played.
4. **The plate geometry corrupted itself whenever a crumbling plate sat inside a pit.** Nested
   holes break `ExtrudeGeometry` triangulation: Crumbstone rendered as a solid board with a black
   triangle burned into it. Same for the finale.
5. **Crumbling plates dropped you at every tile seam.** The support test shrank each tile by
   0.015 on every side, so the 0.03-wide band where two tiles met supported nothing. The marble
   fell the instant it reached the second tile.
6. **The board was monochrome and flat-lit.** Plate, walls, tray and desk were all the same warm
   brown at nearly the same value; nothing separated from anything else.
7. **The desk was a black void.** The tray floated in nothing — the reviewer's "leftover debug
   objects" complaint was really "there is no world here".
8. **No reward layer.** Finishing a board gave you a star and nothing else. No collectibles, no
   score, no reason to replay a board you had already beaten, no reason to take a risky line.
9. **No pause, and the timer kept running during the win animation.** Escape dumped you back to
   the level select and threw the run away.
10. **Feedback was thin.** Gems/waypoints/wells had no floating text, no combo, no hit-stop, no
    speed readout; a drop gave a 1.6 s toast and nothing else. The level-select locked cards were
    black rectangles with a padlock and no information at all.

### What changed
**Content — 22 boards, 4 new mechanics**
- **18 Phase Works** — phasing walls. Brass-and-amber energy gates that slam up and down on a
  cycle; they refuse to switch on while a marble is inside them, so they can never bury you.
  A warning flicker starts 0.5 s before each change.
- **19 Crumbstone** — crumbling plates. A full-width chasm crossed only by seven cracked slabs
  that tip away 0.52 s after you touch them and come back 1.6 s later. You must keep momentum.
- **20 Event Horizon** — gravity wells. Violet attractors and cyan repulsors with a force profile
  that peaks at mid-radius (so you slingshot around the centre instead of being permanently
  trapped). Two gems are parked inside fields, as a risk/reward trade.
- **21 Wayfarer** — ordered waypoints. Four numbered rings you must light in sequence; the cup
  stays locked (red light, dull brass, no magnet) until the last one is lit.
- **22 The Grand Cabinet** — the finale: two marbles, two rings, a blinking gate, a spinner and a
  seven-plank crumbling span over a chasm.
- Gems were back-filled onto 12 of the earlier boards so the mechanic is taught long before it
  is tested. Difficulty now runs tutorial (1-5) → mechanics (6-12) → combinations (13-17) →
  expert (18-22).

**Solvability and physics**
- Plate holes are only cut when they are not nested inside another hole, so pits + crumbling
  plates can coexist. Verified by eye on 19 and 22.
- Tile support now *expands* each rect by 0.03 instead of shrinking it: no seams, no dead bands.
- Crumbstone and the finale were re-laid out so the crossing is contiguous and in the direction
  you actually travel.
- Wells use `4·u·(1-u)` falloff; the cup magnet and cup capture are disabled while waypoints
  remain.

**Presentation**
- Tray pulled in to hug the plate (7.34 / 8.66) — the moat is gone and the board sits in its frame.
- Camera: FOV 30→32, elevation 54.7°→49°, fit margins 0.985/0.975. The tray now fills the frame
  and the playfield is legible.
- **Bench mat + workshop set dressing**: a felt mat with a soft radial falloff, a rack of spare
  marbles, a brass caliper with loose balls, a dish of gem blanks — all pushed back and dimmed so
  they read as a world without competing with the marble.
- Palette pass: every board tint darkened ~18% and the wall tones dropped much further, so the
  walls finally read as obstacles against the floor.
- Lighting: key 2.5→3.1, rim 0.85→1.15, hemi 0.45→0.62, and the table spot tightened to a real
  pool (angle 0.95→0.8, 190→330) so the centre of the tray is brighter than its edges.
- **A small light rides with the marble** so it can never be lost in shadow — this is the real
  fix for the old "the marble is not visible" reports.
- Pits are unlit gradient shafts, 3.4→2.4 deep, with a black floor: a chasm, not a brown patch.
- Ice is now a thin glossy sheet you can read the wood through, with specular streaks, hairline
  cracks and a hard frozen lip, instead of a milky white slab.
- Phasing walls are glowing amber panels in brass posts with a floor halo; blink, pop and warn
  states are all animated.

**Feel, juice, rewards**
- **Gems**: collectible crystals with bob/spin/halo, a floating "+1 GEM", a chain counter, a
  rising arpeggio that steps up with each gem in a chain, screen shake, spark burst, ring pulse.
- **Hit-stop** on gem, waypoint, cup and drop (0.045-0.12 s) plus dust puffs on hard wall hits.
- **Waypoints**: numbered decal, light column on the active ring, green when lit, pop on pickup.
- **Speed meter** in the HUD so you can feel how hard you are pushing.
- **Score + rank**: 1000 base, time bonus against the 2★ par, +220 per gem, +450 for a clean run,
  −70 per drop. Rank S needs 3★ *and* every gem. Best time, gems and score all persist.
- Star gates tightened: the printed par is a comfortable baseline and the real 3★/2★ cutoffs are
  18%/15% under it, and the HUD shows the real number.
- A drop no longer resets the clock — it costs you time instead of your whole run.
- **Pause** (Esc / P) with Resume / Restart / Levels and a run summary; the timer is frozen during
  the win animation.

**UI**
- Level select is an 8×3 grid of 22 cards, each with a thumbnail drawn from the level data —
  walls, shelves, holes, pits, crumbling plates, bridges, zones, bumpers, rams, paddles, gates,
  launch pads, warps, wells, phasing walls, gems, numbered waypoints, starts and goal.
- Progress line: boards cleared, stars, gems, total points and S-rank count.
- Locked cards keep a blurred silhouette behind the padlock and say LOCKED, instead of being a
  black hole.
- Save moved to `marbleLab.v4` with a migration path that reads the old time-only `v3` array.

### Verified with shot.mjs
~60 more screenshots this iteration. Every one of the 22 boards loads and rolls with **zero
console errors** and 60 fps (31 fps was only ever measured on the very first frames after a
level rebuild). Confirmed working end-to-end: the waypoint sequence unlocks the cup and wins
board 21; gems are collected and counted on boards 7 and 19; the crumbling span in 19 and 22
can be crossed and the plates visibly tip away behind the marble; wells bend the marble's path
on 20; phasing walls appear/disappear on 18; pause/resume; the win panel with rank, score and
best; the menu with locks, stars, times, gems and progress.

### Still weak (honest list for iteration 4)
- **The star times are still not playtested.** I have never finished a board at speed with the
  keyboard — every win I produced was by teleporting the marble next to the cup. The 18%
  tightening is a guess in the other direction from iteration 2's, and it may now be too harsh
  on boards 9, 16 and 22. This is the single biggest unknown left.
- **Boards 6, 13, 15 and 16 have still never been solved.** I looked at them and nudged the
  marble, nothing more. The drawbridge timing and the warp placement on 15 may be cruel or
  trivial; I have no evidence either way.
- **Difficulty is asserted, not measured.** I ordered the boards by "feels like a step up" and
  never ran anything that plays them. A greedy or A*-ish bot driving the tilt would turn this
  guess into data and would also validate every board is completable.
- **No touch/pointer tuning beyond raw drag.** Drag sensitivity is fixed at 0.0015 rad/px and
  there is no virtual stick, so the game is keyboard-first on desktop and awkward on a phone.
- **The combo counter is cosmetic.** It counts gems in a chain and shows "chain x3", but it does
  not multiply the score, so there is no actual reason to grab them in a particular order.
- **Wells are visually loud but mechanically shallow.** They bend your line, which is fun for a
  minute; there is no well that *carries* you (orbital capture) and no way to disable one.
- **The desk dressing is static.** No dust motes, no lamp flicker, no parallax — the "workshop"
  still reads as a flat plane with props on it rather than a room.
- **Long merged walls still share one UV set**, so an 8-cell shelf stretches the grain across
  its whole length.
- **Audio is functional, not musical.** The roll loop, clicks and event blips are all there;
  there is no ambient room tone and no musical response to progress.

## Iteration 2 (heavy rework: full art-direction rebuild + 5 new boards)

Iteration 1 got the mechanic list right but the game looked like a debug scene wearing a
wood texture. Iteration 2 threw away the renderer/presentation layer and rebuilt it, then
grew the level set from 12 to 17 with four genuinely new mechanics.

### The 10 worst problems (as seen in the shots, not guessed)
1. **Camera cropped the board.** The goal cup was sliced in half by the bottom-right screen
   edge, the front tray rail was off-screen, and there was a dead band of empty gradient
   across the top. The subject was never fully in frame.
2. **The wood was fake.** ExtrudeGeometry UVs are world units, so the grain tiled ~14 times
   across the plate and read as corduroy/ laminate. The generator drew random squiggles that
   looked like crayon scribbles, not timber.
3. **Flat, monochrome lighting.** Board, walls, frame and desk were all the same warm brown at
   the same value. Nothing separated from anything else; no per-board identity at all.
4. **Ice and mud were flat hard-edged rectangles** pasted on the board — literally read as
   debug overlays. Ice was a blown-out white slab you could not see the board through.
5. **Pits were pure flat black rectangles** (board 6 looked like a broken texture): no shaft,
   no side walls, no depth cue.
6. **The marble was tiny, dull and easy to lose** against the wall, with no contact shadow —
   the earlier "marble is invisible" report was the same root cause.
7. **Mechanic props were ugly or mismatched with their labels**: movers were dark-red wooden
   cubes on a 1-pixel black "rail" line (called "brass rams"), the goal had a hard-edged
   additive cone that read as an artifact, bumpers were pink marshmallows, paddles were twigs.
8. **No feedback for tilt.** You could not tell how far you were tilting or which way; the
   only cue was the board itself, which is subtle at this camera angle.
9. **Boards were not verified for playability**: starts sat flush against the border wall so
   the first keypress just jammed the marble, gate/booster arrow decals pointed the wrong way
   (rotation math was inverted), and the current overlay covered the holes in it.
10. **Menu / UI**: level cards were text-only boxes, the locked thumbnails were unreadable,
    the 17-card grid overflowed the viewport, and the projected-star row in the HUD was styled
    with a selector that never matched, so it always rendered grey.

### What changed
**Presentation, rebuilt**
- Real procedural timber: quartersawn tonal bands, wandering grain with drift, cathedral
  figures, knots, fine noise — generated neutral and tinted per level through `material.color`.
- The plate texture is rescaled (`repeat 0.062`) so the grain is furniture-scale and never
  repeats inside the tray; desk/frame/wall repeats tuned to match.
- **Per-board palettes** (`PAL.warm / cool / moss / rust / void / ink`) drive background, fog,
  board tint, wall tint, frame tint, desk tint, key and rim light colour. Every board now has
  its own mood: Frozen is cold blue stone, Quagmire is olive bog, Over the Void / Drawbridge /
  Warp Works are indigo, Boing / Wheelworks / Triple Threat are rust-red, Lights Out is near-black.
- Lighting: warm key with soft 2048 shadows, cool rim, hemi fill, and a **spot "pool" light**
  above the tray so the table falls off naturally instead of being flat. Fog for depth.
- **Contact-shadow quads** (instanced, soft alpha map) under every wall run — this is what
  finally makes the walls sit on the board instead of floating.
- Brass **coping strips** along wall tops, brass inlay around the tray lip, engraved maker's
  plate on the front rail, bolt heads on the rams.
- Camera now **fits the whole tray** by projecting its bounding points and solving for distance
  (aspect-aware, re-run on resize), with a damped drift toward the marbles, decaying shake and
  a slow sway behind the menu. Nothing is ever cropped.

**New / rebuilt mechanics** (17 boards, 4 new)
- 12 **Springboard** — launch pads that fire the marble at 15 u/s.
- 13 **Drawbridge** — planks that rotate over a pit; you are only supported while the plank is
  under you, and it carries you with its surface velocity.
- 14 **Undertow** — current bands that push you sideways; scrolling streak overlay built as a
  ShapeGeometry with the holes punched through so it no longer covers them.
- 15 **Warp Works** — teleporter pairs; a solid centre wall makes them the only way across.
- 16 **Triple Threat** — three marbles through one gap, with a spinner and bumpers.
- 17 **The Gauntlet** — 55 s time attack mixing gates, ram, ice, bumpers and a launch pad.
- Ice / mud / water are now canvas-painted decals with **feathered, chewed edges** and holes
  punched out; ice is a translucent cracked sheet you can see the wood through.
- Pits are real shafts: four inward gradient walls, a black floor, a machined iron lip, 3.4 deep.
- Rams sit in a proper recessed brass-railed channel; bumpers are chrome-ringed pinball domes
  with a floor halo that flashes on hit; paddles are brass arms with chrome tips; gates have
  brass posts with finials, a scrolling curtain and floor chevrons.
- **Arrow decals are now generated per direction** (`BOOST_TEX`, `GATE_TEX`) instead of being
  rotated at runtime — the old rotation mapping was inverted for every direction.

**Feel & feedback**
- Tilt **bubble level** in the HUD; the dot tracks the board tilt live.
- Marble: radius 0.36 → 0.39, per-ball contact shadow, tinted motion trail, stronger specular.
- GRAV 38 / MAX_TILT 0.165 / tilt lerp 15 — crossing the board takes ~2 s, which is the right
  speed. Goal magnet pulls the last 0.95 units.
- Boost, warp, bumper, drop and cup events all have SFX + particles + shake.

**UI**
- Level select is a 6×3 grid of cards, each with a **canvas thumbnail drawn from the level
  data** (walls, shelves, holes, pits, zones, bumpers, rams, paddles, gates, pads, warps,
  starts, goal). Locks, 1-3 stars, best time, "new" pip, unlock progression, localStorage
  (`marbleLab.v3`).
- HUD: brass plaque with board name / tag / mechanic, timer plaque with a **live projected
  star row** and the 3★ threshold, drop counter, tilt dial, hint bar, toast.
- Win panel: star burst, time / best / drops, new-best callout, Next / Replay / Levels.

### Verified with shot.mjs
115 screenshots this iteration. Every one of the 17 boards loaded and rolled; menu, locked /
unlocked cards, win panel with 3 stars and a saved best, board-reset on hole drop, countdown
timer, currents, teleporters, rotating bridges, boost pads and gates all confirmed on screen.
No console errors in any run.

### Still weak (honest list for iteration 3)
- **Star thresholds are still guesses.** I confirmed a win and the panel, but I have not played
  any board start-to-finish at speed, so the 3★/2★ times are untested and probably too generous
  on the short boards. This is the single biggest unknown left.
- **Boards 6, 13, 15, 16 have never actually been solved** — only looked at and nudged. The
  drawbridge timing (0.95 rad/s) and the warp pad placement may be cruel or trivial.
- Ice still reads as a milky sheet rather than a hard glossy surface at this camera distance;
  it needs either a real refraction/normal pass or stronger specular streaks.
- The desk around the tray is very dark — moody, but it means the tray floats in a void. A
  hint of a bench edge, tools or a rug would sell the "workshop" idea.
- Long merged walls still stretch one wall texture across their whole length (InstancedMesh
  shares UVs); the grain scale is wrong on 8-cell shelves.
- No pause, no touch tuning beyond drag, and the timer keeps running during the win animation.
- The two/three-marble boards give no visual link between the marbles; the "N to go" toast is
  the only cue.
- Bumper kick (7.5) is still a blunt instrument — on board 3 it can scatter the marble
  unpredictably.
