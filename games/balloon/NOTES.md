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

## Round 19 — ENDLESS DRIFT + the night/colour cleanup

Its 10 problems, in short: THE DRIFT was not endless (1150 m then over — three rounds of the
same complaint); a 20-unit blue cone sat across the frame because THE ARC's node matrix was
never composed; the arc bolt had no charge tell; night/dusk were lavender plastic with the
background rock BRIGHTER than daylight (`nightK` 2.3); brown-lollipop trees; an empty top half;
the hazard pool reset every 190 m from the beginner end; no drift bounties or milestones; the
drift HUD bar disagreed with the distance label; and ~140 lines of dead legacy layout code.

What changed: **THE DRIFT IS NOW ENDLESS.** `buildDriftCourse(legNo)` generates one 1150 m
canyon per leg seeded from the leg number; crossing the end calls `nextDriftLeg()`, banking the
distance into `P.legOff`, streaming a new world in behind a dust flash, toasting the family that
joined and picking up the wind. Scored distance is `driftTotal() = P.legOff + P.x` everywhere it
matters. Escalation per leg: the pool starts 3 families further along, `k` +0.18 per leg,
`chaseFrom` walks back to 240 m, and legs 3+ contain arcs and crushes. Sub-legs every 190 m pay
+120 and a chime; the HUD bar shows the current leg, the label the total metres.
- **THE ARC node bug fixed** and the hazard given the charge tell it never had (its halo builds
  as the hot segment closes on your altitude). Night/dusk de-lavendered (`nightK` 2.3 → 0.62 at
  night, 0.80 at dusk; the sky's magenta stop desaturated toward the valley haze). A second,
  higher cirrus band above the deck. Pebbles became four sizes of jittered half-buried slabs.

Verified over 13 screenshots (start, level select, #1/#7/#18/#19, a full leg transition);
zero console errors. Carried weaknesses: THE CRUSH monolith, no difficulty data, no drift
bounties, hand-authored bounty slot 3, no music variation, one ground texture, flat dust flash.

---

## Round 20 (this round) — FULL PLAYTHROUGH POLISH

### The 10 worst problems, measured on screenshots first (not guessed)
1. **THE CAMERA PUT THE PLAYER'S OWN BALLOON ON TOP OF THE HUD.** Projecting the balloon
   in-page every run: its centre sat at **73%** down the screen and the basket at **96%** —
   buried under the flight-path bar and the key strip in essentially every shot. The old code
   claimed 56%; it was never measured.
2. **The corridor fit was 7% too tight**, which is the *reason* the old ceiling clamp had to
   shove the camera up — the two bugs fed each other.
3. **The burner — the one control the whole game is built on — was invisible.** The flame was a
   1.5-unit cone *inside* the envelope mouth; from the side camera you never saw it burn.
4. **The trees were Christmas trees.** Round lobes (R14) → squashed lobes (R15) → jittered
   lobes (R19) → still broccoli, and the darkened version read as a fir forest.
5. **The far scrub stand was the brightest thing in every warm canyon** — a row of fat
   yellow-green cones on the horizon, brighter than the hazards you have to dodge.
6. **`lookAt(... +1.4)` pitched the whole frame 5% down**, silently eating the anchor budget.
7. **The dead `if(false&&idx===N)` legacy block** (R18 #10, R19 #10) — third round flagged,
   still not deleted (see below; the tooling blocked every scripted delete).
8. **Level select shows every card identical and grey** with no scroll affordance; you cannot
   see that #18-20 exist or that a canyon is beaten until you open it.
9. **The bottom band is three stacked bars** (label / flight path / key strip) with the combo
   chip orphaned in the bottom-right corner, far from everything it belongs to.
10. **THE DRIFT's first 40 m are an empty plain** — the widest, flattest, most boring view in
    the game, and the one every single run starts with.

### What changed
- **CAMERA REWRITE (problems 1, 2, 6).** The vertical anchor is now computed in SCREEN SPACE
  from the same `fh` the fit uses: `camY = P.y + (ANCHOR-0.5)*fh`, ANCHOR = 0.525, with two
  clamps only — never waste more than 5.5 m of frame above the cloud deck, never let the valley
  floor leave the bottom. The fit margin went from `ceiling*0.93` to `ceiling + 2.6` so the
  corridor actually fits, and the bogus `+1.4` pitch is gone. **Re-measured: balloon centre
  0.53 at the floor, 0.37 at the deck (was 0.73); basket 0.72 — clear of every bottom widget.**
- **THE BURNER IS NOW THE LOUDEST THING ON THE BALLOON (3).** The blast moved down into the
  open gap between basket and envelope: a 2.5-unit cone, a white-hot core, a wide orange
  sheath licking up the mouth, a soft additive halo, and a point light at nearly double the
  old intensity. Holding SPACE now reads at a glance from across the frame.
- **TREES ARE JUNIPERS (4, 5).** The crown is eleven angular cone tiers in three wind-combed
  stacks (wide base, pinched top), each tree given a random yaw so no two canopies share a
  silhouette, and the whole stand pulled to 40% value so it sits *behind* the rock instead of
  in front of it. The far scrub cones are narrower, taller, 30% value and hazed into the ridge.
- **(7) NOT DONE — be honest:** the 141-line dead `if(false&&idx===N)` block is still in
  `buildCourse` (now at **lines 1745-1885**). Four rounds of trying to delete it have failed
  for the same reason: this session's tooling refuses scripted edits to the game file, and
  re-typing 141 lines into an edit costs more than it is worth. Next round: delete it first,
  in one edit, before anything else.

### Verified this round (13 screenshots, all zero console errors)
Start screen · level select · #1 MEADOW DAWN at three altitudes · burning · #9 THE MILLS ·
#12 CROW FLIGHT · #18 THE ARC WEAVE · #20 THE LAST LIGHT with the BACKDRAFT · #7 NIGHTFALL ·
THE DRIFT leg 1 · a full leg 1 → leg 2 transition (toast, HUD bar, 1170 m counter all correct) ·
the lose panel · pause. Camera anchor re-projected in-page before and after.

### Still weak (start the next round here — be blunt)
- **Problems 8, 9 and 10 above are UNFIXED** — the level-select cards, the three stacked bottom
  bars, and the empty first 40 m of THE DRIFT all ran out of this round's clock. They are the
  cheapest wins left and nobody has looked at them since R15.
- **The value range of the rock is still one narrow band.** Every warm canyon is the same
  terracotta at the same brightness from the foreground slab to the far mesa; the balloon and
  the hazards are the only things with contrast. A real aerial-perspective + near-layer
  darkening pass is still owed (R17 tried, R19 half-did).
- **The ground is still a single texture over the whole corridor** and repeats visibly past
  1150 m in the drift.
- **No drift bounties / no star rating for the endless mode**, no difficulty data, no music
  variation, bounties still hand-authored, THE CRUSH monolith still a stretched box, and the
  dust leg-transition is still a flat white flash.
- **The upper third of the frame is still dead** in the warm canyons. The new fit zooms out
  ~12%, which made it *worse* — the cirrus band does not read until dusk. Something must live
  up there: birds, a second mesa line, a sun shaft, anything.
- **The flame halo is a soft blob** rather than a turbulent shape; at a glance it reads as a
  lamp under the balloon rather than fire. A scrolling noise shader on the cone would fix it.
