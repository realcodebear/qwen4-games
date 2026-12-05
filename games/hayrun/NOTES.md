# Hay Run - round notes

## Earlier rounds (summary)
**R1** start screen, analog steering wheel, stable suspension, solid colliders + spatial hash,
chase camera, delivery sequence + stars, engine audio, particles, milestone posts, first HUD.
**R2** art direction: ACES + bloom + grade, PMREM env, sky shader, hill rings, clouds, patchwork
ground, textured road, `groundH()`, wind-swayed crossed-quad grass, round bales, detailed
tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R3** camera framing, off-road rumble, load warnings + GRIP bar.
**R4** campaign: contracts (quota + clock + load), score/combo, stars + best score in localStorage,
level-select grid, golden prize bales, mud, logs, cattle + horn, clean-driving combo, hit-stop,
floating score, rain/fog/night looks, river valley + bridge, landmarks.
**R5-R7** score/star bug fixed, camera pulled back and re-framed twice, art direction pass.
**R8-R9** content: 12 contracts / 36 stars, sheep flocks, oncoming lorries, jump kickers with a
real air state, 12-card menu; checkpoint gates with a perfect line + streak multiplier,
low-poly canopies with camera dissolve, S/A/B/C ranks, speed lines + skid marks.
**R10-R12** camera pulled closer/lower, game feel (handbrake became a real drift, steering
retuned, verge assist, road widened, skid marks, drift FX, gate HUD pill), art pass.
**R13** windfall bales, bulls, farm barriers, 4 new contracts (16 / 48 stars), 8 gates, fixed a
real `hide is not defined` crash, intro tips turned into a queue.
**R15** geometric gate fade, camera re-framed (boom 26.5 m), BACK ON THE LANE chevron, WINCH,
real pause, water shader fixed, sky haze/cirrus, ranks earned on the lane, tips re-stacked.
**R16** 3-2-1-GO countdown, gate arch dissolves as a whole and early, OFF ROAD threshold 8.5 m,
HUD decluttered, pale gravel lane edges in `dirtTex`, milestone posts sunk, a real loss card.
**R17** camera no longer cranes over canopies (sideways dodge instead), a 2048 px world-aligned
macro map for field structure, ground palette rebuilt, exposure/fog/hills re-balanced, the right
edge became one instrument column, messages moved to the left gutter, the arch got timber mass.

## Round 18 - focus: NEW CONTENT (a second mode, two new contracts, a new hazard)

### The 10 worst problems I could see after playing 8+ screenshots
1. **One mode, forever.** 18 contracts on the same 866 m lane; after 48 stars there is nothing
   but chasing your own best score. The single biggest gameplay gap, carried since R4.
2. **The hazard vocabulary stopped growing in R13.** Every contract after 13 is the same 11
   objects re-scattered. Nothing in the game changes how you *drive*, only what you dodge.
3. **A full-screen yellow wash whenever you passed a golden bale or windfall.** The additive
   beacon columns (prize `beam`, stray `glow`) are 2.6-5 m radius and the chase camera sits
   20 m back, so you drive *through* them and they smear the whole left half of the frame
   (seen in 2 of 6 shots).
4. **The menu could not fit the campaign.** Adding two contracts pushed the panel past the
   bottom of a 720 px screen: the START row and "or press space" were clipped and the sound
   button was hidden behind the panel.
5. **A checkpoint arch could stand in the middle of a hazard.** Gates are placed on fixed
   fractions and hazards never told the gate planner where they were, so an arch and a log
   shared the same 20 m of road.
6. **The rig is parked on grass in the menu**, cut in half by the panel, on the wrong side of
   the frame from the thing the player is choosing.
7. **The near-field meadow is still texture only** (R17 carry-over) - no blades in the first
   20 m.
8. **The crop fields are still lime-green walls of cubes** with a hard rectangular edge and a
   brown soil border, visible from every contract that passes FIELDS.
9. **The camera is so close that the load fills the bottom third** and hides the road 30 m
   ahead; the trailer's rear rail touches the bottom edge of the frame in most shots.
10. **No feedback that a mode is different.** Anything new has to say what it is in the first
   two seconds, or the player never finds it.

### What changed (this round)
- **NEW MODE: HAY RUSH - a time attack.** A gold "BONUS MODE" card spans the bottom of the
  contract grid. 8 bales, **62 s** on the clock, no patience: a gate pays **+6 s** (+11 s for a
  perfect line, `LV.gateSecs` / `LV.gatePerfectSecs` - contracts still pay 2.5 / 5), windfall
  bales +3 s, and the score is what you have left when you reach the barn. 3 stars at 18 s /
  10 s left, its own best score and medals in localStorage (`SAVE.rushBs/rushSt`, old saves
  load unchanged). Implemented as a virtual 19th level (`ALL_LV`, `RUSH_I`, `bestOf/starsOf/
  setBest`) so every existing system - hazards, gates, weather, delivery, HUD - works in it
  untouched. Rush card, HUD label, intro tip, clock label and the result card all branch on
  `LV.rush`.
- **NEW HAZARD: FLOODED FORDS** (`HAZ.ford`, 5 pools). Water laid ACROSS the lane over a
  gravel bed, with earth kerbs, five stone rip-raps either side and two amber marker posts.
  Animated ripple map, pulsing foam lips. It is the first hazard that is not something you
  crash into: inside it the rig loses 28% grip, takes a constant speed drag, throws a white
  spray off both front wheels (3 pooled puffs / 55 ms + splash sfx), shakes the camera,
  jolts the load and breaks the clean-driving combo. "FORD!" pops on entry.
- **TWO NEW CONTRACTS (18 total / 54 stars):** *17 The River is Up* (thaw, 3 fords) and
  *18 Night of the Fords* (black night, storm, 5 fords, everything else on).
- **Gates now avoid fords** - the planner nudges an arch 40 samples clear of any ford bed.
- **Fixed the yellow wash**: the prize and windfall beacons fade out inside 22 m / 20 m
  (`camera.position.distanceTo`) instead of washing the frame when you drive through them.
- **Menu fits 18 contracts + the mode card**: the grid is 5 columns instead of 4, and the rush
  card is a full-width strip (mode name / medals / best) so it reads as a mode, not a level.

### Verified
Menu (18 cards + rush strip, nothing clipped) -> rush from the menu -> countdown -> drive ->
gate -> HUD in rush mode; contract 17 warping to the barn -> delivery -> win card -> contract 18
unlocked; contract 18 out-of-time fail card; rush result card ("BLISTERING - RANK A", 3 stars,
NEW RUSH RECORD). **Zero console errors on every run.**

### Still weak (start the next round here)
- **Still ONE route.** 18 contracts and the rush all use the same 866 m lane. A real second
  track (or a looped lap mode) is still the biggest content gap and still the biggest risk.
- **The ford is placed but not yet *read*.** From 60 m it is a blue band; it needs a wet
  sheen on the road either side, spray left in the air after you pass, and a proper "wade"
  sound. It also does not slow the trailer's bales beyond the generic jolt.
- **Hay Rush has one difficulty.** No tiers, no ghost, no per-gate split times - the reason to
  replay it is only the high score.
- **The menu rig is still parked on grass** and the panel is still an opaque slab (problem 6,
  not fixed this round).
- **Near-field grass is still texture only**; crop fields still have hard rectangular edges.
- **Camera still too close/low**: the load hides the road ahead (problem 9, untouched).
- Steering is still binary (A/D on/off); the trailer is still not pulled back by the verge
  assist; the gate fade is still a dissolve; bulls are still hard to see at 40 m.
- **Sound has never been heard by a human**; perf only verified in headless Chrome.
