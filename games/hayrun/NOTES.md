# Hay Run - round notes

## Earlier rounds (summary)
**R1-R3** start screen, analog steering, stable suspension, colliders + spatial hash, chase camera,
delivery + stars, engine audio, particles, milestone posts; ACES + bloom + grade, PMREM env, sky
shader, patchwork ground, textured road, `groundH()`, wind-swayed grass, round bales, detailed
tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R4-R7** campaign: contracts (quota + clock + load), score/combo, stars + best in localStorage,
level-select grid, golden prize bales, mud, logs, cattle + horn, clean-driving combo, hit-stop,
floating score, rain/fog/night looks, river valley + bridge; camera re-framed twice.
**R8-R9** 12 contracts / 36 stars, sheep flocks, oncoming lorries, jump kickers with a real air
state, 12-card menu; checkpoint gates with a perfect line + streak multiplier, camera dissolve
under canopies, S/A/B/C ranks, speed lines + skid marks.
**R10-R12** camera pulled closer/lower; game feel (handbrake drift, steering retuned, verge assist,
road widened, skid marks, drift FX, gate HUD pill); art pass.
**R13** windfall bales, bulls, farm barriers, 4 more contracts (16 / 48 stars), 8 gates, fixed a real
`hide is not defined` crash, intro tips turned into a queue.
**R15-R17** geometric gate fade, camera re-framed, BACK ON THE LANE chevron, WINCH, real pause,
water shader fixed, 2048 px macro map, ground palette rebuilt, right edge became one instrument
column, messages to the left gutter, timber gate arch, 3-2-1-GO countdown.
**R18-R19** HAY RUSH mode, flooded fords, 18 contracts / 54 stars; side jobs, seeded learnable
layouts, track records, `spot()` relaxed, `TIME_CURVE`.
**R20-R21** camera boom, dial hub plate, night foliage tinting, fail card names its cause,
side-job panel beats; launch-on-W during the countdown, steering rack 20/26 rad/s, real trailer
collision, floats carry a dark plate, canopy cull widened.
**R22** art direction: sun is the key light again, contract 1 late afternoon, green desaturation,
the lane became dirt, bales made into drums, toast uppercased.
**R23** BLACK ICE + LEVEL CROSSING with a freight train (22 / 66 stars); placement hardened.
**R24** the load went back to hay (axis across the trailer), a warm `MAT.hayLoad`, contract 1's sun
raised, the checkpoint target became a glowing gateway with a light curtain, off-the-lane now costs
the clock (vignette + `-1s`), the result card tells you the next star.

## Round 25 - focus: full playthrough polish

### The 10 worst problems I saw (menu, first seconds, autopilot run, night ice contract, win, fail)
1. **The START button was below the fold.** The menu panel is one scrolling block, so on the
   standard 1280x720 the whole call to action - and the "press space" line - sat off the bottom of
   the screen. The first thing a player sees is a menu that looks cut in half.
2. **The load still did not read as hay.** From the chase camera the bales were flat yellow slabs
   with dark grid lines: a Lambert cylinder under one distant sun has no shading of its own, and the
   R24 emissive that saved it from the shadows flattened it further. Twenty-three rounds of notes
   complained about the load; every round had fixed its colour and none had fixed its SHAPE.
3. **The gate posts stayed after the arch dissolved**, so the chase camera drove straight through a
   6.9 m timber post with a knee brace: a black slab across the middle of the screen with the rig
   hidden behind it. It happened on the first bend of contract 1, every single run.
4. **Roadside props had no camera cull at all.** Barriers, bulls, windfall bales and gates could put
   their geometry between the lens and the tractor.
5. **The side-job panel was green and ticked from frame one.** "STAY ON THE LANE - OK" and "NOT ONE
   BALE OFF - OK" were already satisfied before the wheels turned, so the panel read as broken.
6. **The same warning was printed twice.** Entering black ice fired a toast ("BLACK ICE - grip is
   gone, ease off") directly above the persistent ice chip ("BLACK ICE - grip is gone").
7. **The HUD bale icons were keyed to deck slots, not to the contract**, so the load row showed one
   icon per slot instead of one per bale.
8. **The fail camera can end up inside the checkpoint arch** - the run ended with the words
   "ECK ... T" filling the frame behind the card.
9. **The win card is a cream web modal** in an otherwise oak-and-brass game, and there is no
   celebration in the world when the bales land.
10. **One route.** 22 contracts and the rush still drive the same 866 m lane (R23 #7, R24, untouched).

### What changed (this round)
- **THE MENU FITS.** `#sbox` is now a flex column: title on top, the contract grid + tips in a
  scrollable `#sbody`, and the START row pinned to the bottom where nothing can push it off. Title,
  cards, key chips and help text were all compacted so the whole menu, including the START button
  and the "press space" line, fits 720 px with the tips closed - and the START button stays put with
  HOW TO PLAY open.
- **THE LOAD IS A PYRAMID OF ROUND BALES.** The deck now carries THREE bales across (BALE.sx 1.5 ->
  1.42) with the top two nestled in the grooves, and `SLOTS` is ordered so the first 6, 7 or 8 slots
  always stack neatly (three-across back rows first, then the nestled pair). Every bale geometry now
  carries a **baked radial shade** (dark underside -> bright shoulder) as vertex colours, and
  `MAT.hayLoad` / `MAT.hayRound` use `vertexColors` with the emissive dropped from 0x8a6522 to
  0x4a3410. The drums read as round in every contract's light, day or night, with no extra light.
- **THE CAMERA NO LONGER DRIVES THROUGH PROPS.** (a) Gate posts, braces and lamps moved into a
  `G.posts` subgroup that hides itself within 11 m of the lens. (b) A group-level `camCull()` hides
  any placed hazard or gate group within 7.5 m of the eye. (c) `inst()` grew a `cull` flag: the
  milestone posts and the roadside fences are instanced, so their near instances are scaled to zero
  by `instCull()` (every 0.12 s, matrices restored when the camera leaves).
- **Side jobs start honest.** A keep-job now reads `HOLD` (unticked) for the first 5 s of a run and
  only then flips to `OK`; it still breaks the moment you leave the lane or spill a bale.
- **The duplicated ice warning is gone** (event keeps its sound, the chip keeps the words).
- **The HUD bale row is per contract** (`syncIconCount()`), and `firstFreeSlot()` fills this
  contract's own slots first so a recovered or golden bale always lands where an icon exists.

### Verified
Menu (default and `#all`, 1280x720 and 1280x820), contract 1 from the green light through the first
bend and two gates on the in-page autopilot, contract 21 *Ice and Iron* at night with an 8-bale
pyramid load, a timed-out fail, a delivered win with the card, HOW TO PLAY open, and the menu
preview rig. **Zero console errors on every run; 60.0 fps on the heaviest contract.**

### Still weak (start the next round here)
- **One route** - the single biggest gap, third round running. Either several waypoint sets with the
  world rebuilt per contract, or a genuinely different second mode.
- **The win card is still a cream modal** and the barn has no celebration of its own (no confetti in
  the world, no lanterns lighting up). The fail card is good; the win card is not.
- **The end camera can still land inside scenery** (problem 8): on a fail near a gate or a barn wall
  the frozen frame is scenery. Give the end state its own clean framing shot.
- **Hay Rush has no tiers**, never uses frost or crossings, and has no local top-score board.
- **The ice sheet still reads as a white puddle**, not as ice, and there is no warning before you
  are on it (carried from R23).
- **The train has no shadow** and its headlight stays on in daylight; the crossing boom still leaves
  a 0.8 m gap and its posts have no colliders (carried).
- **The checkpoint banner text is still dark-on-dark** at distance; the arch reads as a brown beam
  rather than a celebration.
- **The farm yard is a hard-edged orange rectangle** of dirt on the grass with no blend at the edge.
- **Cattle and sheep are untextured white boxes** at close range.
- **Sound has never been heard by a human.**
