# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**TWENTY** paper-cut canyons PLUS an endless mode, **THE DRIFT**, which is now a genuine
**stream of legs** — each canyon that ends streams a new one in behind a wall of dust.
Fly the stone, ride the thermals, scoop embers, thread the golden gates, dodge windmills /
fire vents / wisps / carrion crows / kiln fireballs / dust devils / cinder rain / THE BACKDRAFT /
**THE ARC** / **THE CRUSH**, grab the caged lanterns, and light the beacon. **Every canyon
carries THREE BOUNTIES**; 3 stars + a letter rank + a best score per canyon, 6 balloon skins,
endless best-distance record.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO for testing.
Useful test line: `node shot.mjs games/balloon/index.html 3 "eval:[window.__eb.startLevel(0,true)]" wait:1500 "eval:[window.__eb.P.x=window.__eb.course.len-4]" wait:1500`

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
- **R10** — bloom + a custom grade pass, lethal stone as the brightest warm thing with an ink
  outline, the cloud deck rebuilt as a ceiling, mill sails / gate halo / summit beacon rebuilt,
  fog pulled back, UI de-cluttered.
- **R11** — the near shoulder layer was inside the flight lane; pushed back, hazed cooler;
  camera lead and vertical framing re-tuned.
- **R12** — ART DIRECTION: bedded stoneTexture, real butte wallTexture, the painted far range
  deleted, sky re-graded, dune relief + a dry wash + scree fans, the cool accent moved into the
  LIGHT RIG, night is night again, every UI panel recut from fired clay.
- **R13** — cinder rain, THE BACKDRAFT, caged lantern charms (AEGIS / MEND), 2 new canyons,
  2 new skins, 5 new course beats.
- **R14** — FUN AND DEPTH: three named bounties per canyon that tick off live and become the
  stars, banked badges on the level-select card, risk-pays shaving, chain milestones, slow-mo on
  the beacon catch, and the colour reset (cool accent out of the albedo, terracotta rock).
- **R15** — HUD legibility pass: bigger bounty plate, key-cap control row, goal in two lines.
- **R16** — BUGS / CONTROLS / CAMERA / FEEL: the burner no longer dies in six seconds, a
  four-ember opening comb on every canyon, ember magnetism, the balloon is the camera anchor,
  a cast shadow under it, PULL UP is loud, the bottom UI de-cluttered, end panels fixed.
- **R17** — ART DIRECTION: the lavender far-range rectangle became instanced mesa geometry, the
  cloud deck is lit from below (the ceiling is finally visible), the light rig was lowered so the
  envelope stops clipping to white, the sky got a four-zone value story, the grade pass does the
  composition, DAWN/DUSK are warm rock again, the golden gate is a real 3D object, embers are
  crystals, and Kelly green became teal-mint.
- **R18** — NEW CONTENT: THE ARC (a sweeping lightning wall on a rail), THE CRUSH (a monolith
  that slams on a beat), six new course beats, three new canyons (#18 ARC WEAVE, #19 THE CRUSH,
  #20 THE LAST LIGHT) and the BACKDRAFT rebuilt as a real 46-unit WALL with a flame crest.

## Round 19 (this round) — ENDLESS DRIFT + the night/colour cleanup

### The 10 worst problems I saw when I started (screenshotted first, judged harshly)
1. **THE DRIFT is not endless** — flagged in R17, R18 and R19 briefs. 1150 m, generated once,
   then the run ends. Three rounds of the same complaint.
2. **A 20-unit bright blue CONE sat across the right of the frame** on #18. THE ARC's low
   obsidian node was written into its InstancedMesh WITHOUT composing a matrix, so it inherited
   the halo's transform. The most expensive-looking bug in the game was in the flagship hazard.
3. **THE ARC's bolt was a thin white squiggle** beside a fat violet spine, with no tell before
   the hot segment reached your altitude.
4. **Night and dusk were lavender plastic.** The mid and far mesa albedo carried 22-24% cool
   violet, and the near skirt layers were multiplied by `nightK = 2.3` — i.e. the background
   rock got BRIGHTER after dark than in daylight, brighter than anything the player can touch.
5. **The trees were brown lollipops** and the pebbles grey dots (R7 complaint, still true).
6. **The top half of the frame was empty gradient** in every low-flying shot.
7. **The drift's hazard pool reset every 190 m from the beginner end**, so the back half of a
   long run repeated canyons 1-4's vocabulary; no arcs, no crushes, no escalation past 1150 m.
8. **The drift had no bounties, no legs and no milestones** — pure distance, nothing paying out
   except the ember combo.
9. **The drift HUD lied about progress**: the bar showed `P.x % 190 / 190` and the label counted
   local metres, so distance and the bar disagreed.
10. **~140 lines of dead `if(false&&idx===N)` legacy layout code** still in the file (R18 #10).

### What changed
- **THE DRIFT IS NOW ENDLESS.** `buildDriftCourse(legNo)` generates one 1150 m canyon per leg,
  seeded from the leg number. Crossing the end calls `nextDriftLeg()`: the carried distance is
  banked into `P.legOff`, a new course is built and the world streams in behind a dust flash,
  hit-stop and shake, the toast names the family that joined (`LEG 3 · THE ARC`), and the wind
  is faster. Scored distance is `driftTotal() = P.legOff + P.x` everywhere it matters (HUD,
  win panel, `driftSave`). Escalation per leg: the pool index starts 3 families further along,
  `k` difficulty starts +0.18 per leg, `chaseFrom` walks back to 240 m, and **legs 3+ contain
  arcs and crushes** (new drift beats `arcw`, `arcgate`, `arcfield`, `crushb`, `crushmill`).
  Sub-legs every 190 m now pay +120 and a chime ("THE WIND RISES"). The HUD bar shows progress
  through the current leg and the label shows total metres + the leg number.
- **THE ARC node bug fixed** (problem 2) and the hazard made to look as dangerous as it is:
  the bolt core is wider and taller, and its halo BUILDS as the hot segment closes on the
  balloon's altitude — the charge tell it never had.
- **The night/dusk colour reset**: mid and far mesa albedo are far darker and barely cool at
  night (`nightK` is now 0.62 at night and 0.80 at dusk instead of 2.3). The sky's saturated
  magenta middle stop is desaturated toward the valley haze in proportion to how purple it is,
  so dusk/dawn/amber keep a violet hint without the bubblegum wash.
- **A second, higher cirrus band** (22 extra wide, thin additive wisps above the cloud deck) so
  the upper half of the frame has something to travel over. (Cirrus painted INTO the sky texture
  was tried first and deleted immediately — on a 16-px-wide canvas it rendered as hard
  horizontal scanlines.)
- **Vegetation and stones**: the canopy is pulled toward the theme's dry-grass green with
  per-tree hue/value jitter, and the pebble field is four sizes of jittered, half-buried slab
  with per-stone colour variation instead of 70 identical grey dots.

### Verified this round
Start screen, level select, MEADOW DAWN, NIGHTFALL (#7), #18 THE ARC WEAVE at three points,
#19 THE CRUSH, and a full drift leg transition (leg 1 -> leg 2 with the toast, HUD and counter
all correct). **Zero console errors on every run.**

### Still weak (start the next round here — be blunt)
- **THE CRUSH's monolith is still a stretched box** with smeared UVs and a two-bar ink outline
  (R18's #2, untouched — it needs the eroded world-unit geometry the pillars get).
- **The dead `if(false&&idx===N)` block is still in the file** (this round ran out of time; the
  deletion is lines 1745-1885 of `buildCourse`, nothing reads them).
- **No difficulty data.** The autopilot cannot dodge arcs or crushes, so `#autoN` loses #18-20
  by design; nobody has measured where the human curve lands, and the drift leg ramp is a guess.
- **The drift still has no bounties** — it pays distance, sub-leg chimes and ember combos, but
  there is no "reach 2 km", "thread 10 gates in one leg" style objective and no star rating.
- **The upper-middle of the frame is still fairly empty** in the warm canyons; the new cirrus
  helps but only reads at dusk/night, where it is dim.
- **Bounties are still hand-authored** — the third slot rotates by level index rather than by
  what the canyon actually contains (an arc canyon should ask for something arc-shaped).
- **No music variation**, and nothing musical for THE ARC or THE CRUSH; the leg transition has
  a whoosh but no motif.
- **The ground is a single texture over the whole corridor** — at 1150 m+ it repeats visibly in
  the drift, which will read worse as the legs go on.
- **The dust transition is a flat white flash.** It hides the world swap but it is not yet a
  sand-wall you fly through; a scrolling dust sheet would sell it.
