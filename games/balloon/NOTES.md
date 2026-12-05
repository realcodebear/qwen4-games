# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**TWENTY-THREE** paper-cut canyons PLUS an endless mode, **THE DRIFT** — now a stream of short
**LEGS** (~620 m) that each pay a clear bonus. Fly the stone, ride the thermals, scoop embers,
thread the golden gates, dodge windmills / fire vents / wisps / crows / kiln fireballs / dust devils
/ cinder rain / THE BACKDRAFT / THE ARC / THE CRUSH / THE CINDER HOUND / THE MAW, grab the caged
lanterns, and light the beacon. **Three BOUNTIES per canyon** = the stars, a letter rank (D→S, now
shown LIVE in the HUD), a best score per canyon, 6 balloon skins, endless best-distance record.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO.
Test line: `node shot.mjs games/balloon/index.html 3 "eval:[window.__eb.startLevel(0,false)]" wait:2500`

## Old rounds, condensed
- **R1-R6** — unplayable demo -> a real game: flight model, camera, menus, juice, HUD, skins; then
  content (geysers, mills, gates, wisps), a beat-based course generator, instanced buttes.
- **R7 / R12 / R17 — art direction**: stone fBm + butte textures, the balloon rebuilt (lathe profile,
  gores, crown, cables, burner), the light rig, instanced mesas, a lit cloud deck, UI recut from
  fired clay, bloom + a custom grade pass, ink outlines on lethal stone.
- **R8 / R13 / R18 — content**: crows, kilns, dust devils, cinder rain, lantern charms, THE BACKDRAFT,
  THE ARC, THE CRUSH; twenty canyons in all.
- **R9-R11, R15, R16 — readability and feel**: readable rings, `#floorshade`, one HUD panel, key-cap
  control row, a four-ember opening comb, ember magnetism, cast shadow, risk-pays shaving.
- **R14 — depth**: three named bounties per canyon that tick off live and become the stars, badges on
  the level-select card, chain milestones, slow-mo catch.
- **R19 — ENDLESS DRIFT**: streamed legs, distance banked into `P.legOff`, per-leg escalation.
- **R20 / R21 — playthrough polish**: screen-space camera anchor, burner moved into the open gap,
  PULL UP demoted, scoring re-balanced, tutorial dies on first burn, level select rebuilt.
- **R22 — art direction**: real `scene.fog`, bare snags, floor ripples, a near boulder field, the
  burner rewritten as an fbm fire shader, a fresnel rim, one instrument dock.
- **R23 — two new predators**: THE CINDER HOUND (perch -> AIM -> CHARGE -> SPENT, one live at a time)
  and THE MAW (a gravity well with an inward particle stream and ON-THE-EDGE score), canyons 21-23,
  eight new beats, the HOUNDS DODGED bounty, culling of far hounds/maws.

---

## Round 24 (this round) — FUN AND DEPTH: goals you can see, shorter stages, identity

### The 10 worst problems at the start of the round (from 10 screenshots)
1. **THE GAME HAD ONE COLOUR.** Canyons 1, 4, 5, 8, 13 and 21 all rendered as the same brown-purple
   photograph at a different exposure — twenty-three canyons with no visual identity, so progression
   read as "more of the same".
2. **THE RANK WAS HIDDEN UNTIL THE END PANEL.** During a run the only goals were three bounties and
   the ember counter; there was no score ladder to chase, so a run had no rising feeling.
3. **THE DRIFT LEG WAS 1150 m** — two and a half minutes of one idea before anything changed, and the
   flight bar sat at 2% for the whole leg (it read as a broken progress bar).
4. **CLEARING A DRIFT LEG PAID NOTHING.** The world swapped with a flash and no reward beat at all —
   the single most satisfying moment in endless mode was the emptiest.
5. **THE DRIFT HAD NO STARS, NO RANK AND NO LEGS REPORTED.** Its end panel could not tell you what you
   achieved, so there was no reason to beat a previous run other than a number.
6. **THE MAW WAS SILENT AND UNMARKED.** A void that pulls you in and kills you had no sound, no
   screen-edge warning and nothing until the particles began.
7. **THE FIRST DRIFT LEG WAS ALREADY LOSING HEARTS** (2 hearts at 6.5 s in the shot) — an endless run
   that starts as a punishment has no "one more try".
8. **ENDLESS BAR LABEL LYING ABOUT PROGRESS**: "24 m FLOWN · BEST 0 m" over an empty bar.
9. **THE LEVEL SELECT IS A WALL OF NEARLY BLACK CARDS** — locked canyons are unreadable, the theme
   strips added in R21 are invisible, and there is no scroll affordance for 23 cards.
10. **THE DEAD `if(false&&idx===N)` BLOCK IS STILL IN `buildCourse`** (nine rounds flagged).

### What changed
- **THE RANK LADDER IS LIVE (new HUD chip).** `RANK C ▬▬▬` sits under the score for the whole flight,
  fills toward the next letter, and on every tier-up it pops, chimes and throws a `RANK B` float and a
  spark burst at the balloon. `scoreTarget()` now has a real drift ladder (3200 + 7/m + 900/leg)
  instead of re-using the canyon formula, which made endless S-rank at 120 m.
- **DRIFT LEGS ARE STAGES.** `ENDLESS.len` 1150 -> **620 m** (~70 s), so the world escalates twice as
  often and the loop is short. The backdraft now wakes inside the leg (`chaseFrom` is no longer 620 =
  past the end for leg 1).
- **LEG CLEARS PAY.** +500 +260/leg +120/heart left, a rising three-note chord, a teal ring and a
  120-spark burst through the door, a `LEG n CLEARED · +bonus` toast, and **a heart back every third
  leg**. The end panel reports **LEGS CLEARED**.
- **THE LEG BAR MEANS SOMETHING.** Label is now `LEG 1 · 496 m TO THE NEXT LEG · 616 m FLOWN` and the
  bar carries four teal fifth-marks that light as you pass them.
- **PER-THEME ROCK AND FLOOR (the big one).** `STONE_BASE` gives every theme its own stone hue —
  rose (dawn), bone (day), orange (warm), oxblood (amber), slate (storm), blue-grey (night), plum
  (dusk) — and `groundTexture` lays a 30% theme wash over the floor. MEADOW DAWN and STORMFRONT are
  now two different worlds instead of two exposures of one.
- **THE MAW HAS A VOICE.** A persistent two-oscillator sub hum (`AU.maw`) whose gain and pitch track
  the same `k` that drives the pull, plus a **violet screen-edge bleed** (`#mawedge`, screen blend)
  that grows with it — the well is now audible and visible before it can touch you.

### Still weak — start the next round here
- **THE MAW'S ART IS NOW THE WEAKEST IN THE GAME**: pale pink plastic accretion rings on a flat
  violet blob. It needs the paper-cut treatment — dark core, ink outline, a bone-edged membrane ring,
  and rings that are *behind* the balloon in depth order.
- **THE HOUND IS STILL A RED BLOB** (owed since R23). It also still only ever charges head-on.
- **THE LEVEL SELECT IS UNCHANGED AND BAD** (problem 9): locked cards unreadable, theme strips
  invisible, no scroll hint, skins are a text counter rather than swatches.
- **THE DEAD `if(false&&idx===N)` BLOCK IS STILL THERE** — delete it first next round.
- **ENDLESS STILL HAS NO BOUNTIES** and the first leg can still cost a heart before 10 s; the grace
  window and the first 120 m of a leg need to be genuinely safe.
- **Still owed from R22**: a sky with a sun disc and soft cloud decks, mid-distance stone detail, the
  backdraft's flat leading edge, and a grade pass that still muddies the corners (the bottom fifth of
  every shot is a brown smear under `#floorshade` + the dock).
- **The floating "+7 x7" / "x6 CHAIN" texts and the toast banner still collide** in the upper middle
  of the frame; a single toast queue would fix it.
