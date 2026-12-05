# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**TWENTY-THREE** paper-cut canyons PLUS an endless mode, **THE DRIFT** — a stream of legs, each
canyon that ends streaming a new one in behind a wall of dust. Fly the stone, ride the thermals,
scoop embers, thread the golden gates, dodge windmills / fire vents / wisps / carrion crows / kiln
fireballs / dust devils / cinder rain / THE BACKDRAFT / **THE ARC** / **THE CRUSH** / **THE CINDER
HOUND** (it locks your altitude and CHARGES) / **THE MAW** (a void that PULLS), grab the caged
lanterns, and light the beacon. **Every canyon carries THREE BOUNTIES**; 3 stars + a letter rank +
a best score per canyon, 6 balloon skins, endless best-distance record.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO for testing.
Useful test line: `node shot.mjs games/balloon/index.html 3 "eval:[window.__eb.startLevel(0,false)]" wait:2500`

## Old rounds, summarised
- **R1-R6** — unplayable demo -> a real game: flight model, camera, menus, juice, HUD, skins;
  then content (geysers, mills, gates, wisps), a beat-based course generator, instanced buttes.
- **R7 / R12 / R17 — three art-direction passes**: stone fBm + butte wall textures, the balloon
  rebuilt (lathe profile, gores, crown, cables, burner), cool accent moved into the light rig,
  instanced mesas, a cloud deck lit from below, every UI panel recut from fired clay.
- **R8 / R13 / R18 — three content passes**: crows, kilns, dust devils, cinder rain, caged
  lantern charms, THE BACKDRAFT, THE ARC, THE CRUSH; twenty canyons in all.
- **R9-R11, R15, R16 — readability, juice and feel**: readable rings, `#floorshade`, toasts out
  of the play area, one consolidated HUD panel, bloom + a custom grade pass, lethal stone with an
  ink outline, key-cap control row, a four-ember opening comb, ember magnetism, cast shadow.
- **R14 — fun and depth**: three named bounties per canyon that tick off live and become the
  stars, badges on the level-select card, risk-pays shaving, chain milestones, slow-mo catch.
- **R19 — ENDLESS DRIFT**: `buildDriftCourse(legNo)` streams a 1150 m canyon per leg, distance
  banked into `P.legOff`, per-leg escalation, sub-leg bonuses; ARC matrix fixed; night de-lavendered.
- **R20 — playthrough polish**: camera rewritten to a screen-space anchor (balloon 0.53 at the
  floor, 0.37 at the deck), burner moved into the open gap, juniper crowns, fit margin widened.
- **R21 — bugs / controls / feel**: cloud deck pushed behind the lane, PULL UP demoted to a slim
  bottom strip, scoring re-balanced (0.95 s cooldown), pops stack and cap, tutorial dies on first
  burn, burner a third bigger, plants pulled to dead scrub, the upper third given SOARERS and
  motes, level select rebuilt, lethal stone de-plastered.

---

## Old rounds, condensed (R22 and before)
- **R22 — ART DIRECTION.** Real `scene.fog` (front / middle / back), the Christmas-tree cones
  replaced by merged bare snags, scrub lifted out of the lane, floor ripples + cracked mud, a
  120-piece near boulder field, the burner flame rewritten as an fbm fire shader, a fresnel rim on
  the envelope, one fired-clay instrument dock, lanterns and motes rescaled.
- **R20 / R21 — playthrough polish.** Screen-space camera anchor, burner moved into the open gap,
  PULL UP demoted, scoring re-balanced (0.95 s cooldown), tutorial dies on first burn, level select
  rebuilt with theme strips + difficulty ramps, lethal stone de-plastered.
- **R19 — THE DRIFT** became a stream of 1150 m legs (`buildDriftCourse(legNo)`), distance banked
  into `P.legOff`, per-leg escalation, sub-leg bonuses.
- **R14-R18 — depth.** Three named bounties per canyon that become the stars, ranks, slow-mo catch,
  charms (aegis / mends), cinder rain, THE BACKDRAFT, THE ARC, THE CRUSH, canyons 15-20.
- **R7-R13 — art + content passes.** Stone fBm and wall textures, the balloon rebuilt (lathe
  profile, gores, crown, cables, burner), the light rig, bloom + a custom grade pass, ink outlines,
  crows, kilns, dust devils, readable rings, `#floorshade`.

---

## Round 23 (this round) — NEW CONTENT: two new predators, three new canyons

### The 10 worst problems at the start of the round
1. **The vocabulary was finished.** Twenty canyons, one idea each, and after canyon 20 there was
   nothing left to learn — no reason to keep playing, and the last three rounds had added art, not
   content.
2. **Nothing in the game ever moved AT you.** Every hazard was static, patrolling or on a beat.
   The flight was always reactive; there was no duel, no hunt, no moment where the canyon is the
   aggressor.
3. **No hazard used a force.** Every obstacle was a solid shape, so the burner had exactly one job
   (up / down) and never had to *fight* anything.
4. **THE DRIFT ran out of ideas at leg 10** — its POOL was capped, so the last third of every
   endless run was the same nine beats forever.
5. **First build of the hound was invisible**: 1:1 scale, black hide, no ink outline — a smudge
   against storm rock (shot 4 of this round).
6. **First build of the maw flooded the frame**: a 22-unit violet halo plus a full-screen reach
   ring plus a 320-intensity point light turned every night canyon into a purple wash (shot 5).
7. **The maw's pull was 30 m/s²** — more than the burner's 27 — so it could stop the run dead and
   eat you with no counterplay.
8. **Hounds and maws are non-instanced groups**: one drift leg generated 48 hounds ≈ 500 draw calls.
9. **The dead `if(false&&idx===N)` block was still in `buildCourse`** — eight rounds flagged.
10. **New hazards would have had no teaching moment**: the tip is small grey text at the bottom of
    the frame, so the first charge or the first maw would have been an unreadable death.

### What changed
- **THE CINDER HOUND** — a new enemy type with its own state machine: PERCH (bobbing, watching)
  -> AIM (locks YOUR altitude, halo swells, eyes flare white, a lock line draws toward you, 0.70 s)
  -> CHARGE (16-20 m/s straight through the corridor at that altitude, ember and smoke trail,
  rumble) -> SPENT (glides home, then perches again). Passing under or over it during the charge
  pays a DODGED bonus and feeds the chain. Built from an icosahedron body, a cone jaw, a hot spine
  seam, a swept paper-cut wing (a plane read as a red cardboard box) and an ink outline on body and
  head, at 1.5x so it silhouettes at any value.
- **THE MAW** — a new mechanic: a gravity well. Inside `reach` it bends your flight toward itself
  (capped at 15 m/s², 30% of it horizontal, so a clean burn always wins), kills at the core, and
  pays "ON THE EDGE" score for riding the rim. Dark icosahedron core, two counter-rotating
  accretion rings, a tight core halo and particles that stream INWARD along the pull vector.
- **THREE NEW CANYONS**: 21 HOUND RUN (storm), 22 THE MAW (night), 23 THE HUNTED (amber, 660 m,
  the real finale — pack + maws + arcs + slabs + the backdraft from 66%). Each opens with one slow,
  generous specimen of its own idea plus a one-off teaching toast.
- **EIGHT NEW BEATS**: `houndb`, `houndgate`, `houndpair`, `houndrun`, `mawb`, `mawgate`,
  `mawspire`, `huntmaw`, wired into MIX/STEP for the three new canyons.
- **THE DRIFT GOT THEM TOO**: seven new drift beat kinds, three new POOL rows (legs 9-11) and two
  new leg names ("cinder hounds", "THE MAW", "the hunted"), so an endless run now escalates past
  leg 10 instead of repeating.
- **A NEW BOUNTY — HOUNDS DODGED (0/3)**: any canyon carrying three or more hounds asks for it,
  it ticks live in the HUD, it can appear in the third-bounty rotation and it is guarded against
  duplicating the second bounty.
- **Performance**: hound and maw groups are hidden beyond 100 m of the camera, so a 48-hound drift
  leg costs the draw calls of about four.
- **ONE HOUND LIVE AT A TIME.** A pack beat fired three charges down the same corridor at the same
  altitude — an unavoidable wall of teeth. Only one hound may be in AIM or CHARGE at once; the pack
  now hunts in sequence, and the lock line was shortened and dimmed so it stops reading as a laser.
- **Tuning passes** after seeing the shots: pull force capped, maw halo 22u -> 10u, maw light
  320 -> 55, hound scaled out and outlined, wings re-shaped, lock range 46 -> 58 m so the
  telegraph always happens on screen.

Verified with 18 screenshots: start screen, level select (now "THE TWENTY-THREE CANYONS",
69 stars), canyons 21 / 22 / 23 in play, a hound charge and dodge, the maw field, endless legs 1
and 5, and the win panel: **zero console errors on every run.**

### Still weak — start the next round here
- **THE HOUND IS THE WEAKEST ART IN THE GAME.** It reads as a red blob with a red triangle. It
  needs the same paper-cut treatment as the balloon: a lathe-profile body, a wing membrane with a
  bone edge instead of a flat triangle, an ink outline on every part, and a hide that is charcoal
  with hot seams rather than emissive red.
- **THE MAW has no audio and no warning.** It is silent, and the pull is only visible once the
  particles start. A low hum that rises with `k`, and a screen-edge violet bleed, would make it
  legible before you are caught.
- **The hound only ever charges head-on.** A second behaviour (a dive that tracks you, or a pack
  that pincers from above and below) would double its value for little code.
- **Maw embers can sit inside the pull field**, so the reward costs a heart. They should be laid
  on the rim, outside `r*2`.
- **The dead `if(false&&idx===N)` block is STILL in `buildCourse`** (~140 lines, eight rounds).
  It is inert but it is the first thing to delete.
- **Still owed from R22**: per-theme rock hue, mid-distance stone detail, a sky with a sun disc and
  soft cloud decks, the backdraft's flat leading edge, no stars/bounties for endless mode, and a
  grade pass that still muddies the corners.
