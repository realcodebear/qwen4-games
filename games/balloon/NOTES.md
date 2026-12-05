# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**TWENTY-SIX** paper-cut canyons PLUS an endless mode, **THE DRIFT** — short **LEGS** (~620 m).
Fly the stone, ride the thermals, scoop embers, thread the golden gates, dodge windmills / fire
vents / wisps / crows / kiln fireballs / dust devils / cinder rain / THE BACKDRAFT / THE ARC /
THE CRUSH / THE CINDER HOUND / THE MAW, **COOK THE LANTERN SIPHONS**, **ride above THE SURGE**,
grab the caged lanterns, and light the beacon. **Three BOUNTIES per canyon** = the stars, a letter
rank (D->S, live in the HUD), a best score per canyon, 6 balloon skins, endless best distance.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / addFever / startInflame / P / course / scene / world / st / AUTO.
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
  scoring re-balanced, tutorial dies on first burn, level select rebuilt.
- **R22 — art direction**: real `scene.fog`, bare snags, floor ripples, a near boulder field, the
  burner rewritten as an fbm fire shader, a fresnel rim, one instrument dock.
- **R23 — two new predators**: THE CINDER HOUND and THE MAW, canyons 21-23, eight new beats.
- **R24 — FUN AND DEPTH**: the live RANK ladder chip, drift legs cut to 620 m, leg-clear bonuses,
  per-theme `STONE_BASE` rock, the MAW hum.
- **R25 — one colour no more**: `groundTexture` from the theme, the HOUND given a silhouette, the MAW
  turned into paper-cut black, a toast QUEUE, a labelled CHAIN dock.
- **R26 — the core verb was invisible**: the burner rebuilt at the geometry level, a fire-light pool
  on the floor, the envelope glows from inside while burning, the CHAIN dock stopped lying.
- **R27 — the frame got light and depth**: the pale cardboard mesa layers killed (fog to 330, a real
  value stack), a REAL sun above the crests, split toning (amber highlights / teal shadows), a
  foreground butte band, the lantern and snags re-valued, the bounty plate made readable.
- **R28 — NEW CONTENT**: THE LANTERN SIPHON (the first offensive verb — latch it and HOLD THE BURNER
  to cook it), THE SURGE (the corridor breathes), canyons 24-26, seven new beats, two new bounties.

---

## Round 29 (this round) — FUN AND DEPTH: the run finally has an ARC

### The 10 problems I saw (15 screenshots across levels 1, 2, 21, 24, 25, 26)
1. **A RUN HAD NO ARC.** Twenty-eight rounds of "dodge a shape, reach the beacon": the score crept
   up at a constant rate and nothing ever changed about *how* you flew. No build-up, no peak, no
   climax. This is the single biggest reason the game does not feel addictive.
2. **THERE WAS NOTHING TO SPEND.** The chain and the heat gauge were both pure meters with no
   payoff behind them; reward and resource were the same thing.
3. **THE SURGE WAS A FLAT ORANGE RECTANGLE.** A 256px tile repeated across a 70-unit plane with no
   fade at either end, so the lake had a hard vertical cut where it started and stopped, and the
   marbling was too faint to survive the stretch. In THE SURGE and THE RECKONING the lower half of
   the frame became one smooth gradient with a straight edge: a UI panel, not fire.
4. **THE SURGE STILL HAD NO WARNING BEAT AND NO SOUND** (owed since R28). Lethal the instant the
   surface crossed you; the only tell was the surface itself.
5. **THE SIPHON WAS STILL A DOODLE** (owed since R28): no voice, and the burn progress was told only
   by a lantern swelling in its belly — unreadable while you are also flying.
6. **ONE HEART LEFT LOOKED EXACTLY LIKE THREE.** The most tense moment in the game had no signal.
7. **NO NEW GOAL TYPE.** All 78 bounty slots across 26 canyons were one of eleven existing kinds.
8. **THE START SCREEN NEVER MENTIONED THE NEWEST IDEA**, so a returning player had no idea what the
   bottom-right dock was for.
9. **THE END PANEL KEPT NO RECORD** of anything you did beyond time and score.
10. **THE DAWN/AMBER THEMES WASH THE WHOLE FRAME TO ONE HUE** during a hot moment — the balloon
    stopped separating from the rock exactly when the game was loudest.

### What changed
- **INFLAME — the fever the run builds toward (the big one).** Every dangerous thing in the game
  feeds one meter: an ember +0.085, a golden gate +0.20, a lantern +0.14, a close shave +0.030, a
  hound dodged at point-blank +0.12, the maw halo +0.09, the flame line +0.075, **cooking a siphon
  +0.30**. It BLEEDS at 0.045/s the moment the chain lapses, so only risky flying fills it.
  At full, the envelope CATCHES for **9 seconds**:
  - **DOUBLE SCORE** — `addScore` is the single funnel for every reward in the game, so the fever
    doubles the whole economy at once.
  - **The burner will not cool** (a whole new branch in the heat block) and throws 22% harder.
  - **The ember magnet doubles** (9 m -> 17 m) and the catch radius widens.
  - **The hero object reacts**: the envelope emissive ramps 4x and pulses, the fresnel rim shell
    triples, a fire trail streams off the basket and soft embers roll off the envelope.
  - The frame gains a hot rim, the dock turns white-hot, and the entry is a hit-stop + a 0.75 shake
    + a flash + two rings + 78 particles + a rising five-note arpeggio.
  - **Arriving at the beacon still lit BANKS the flame** for 700 + 150/flame, so the run ends on a
    peak you chose to build. A hit kills it and quarters the meter.
- **A NEW BOUNTY KIND — `flame`: LIGHT THE ENVELOPE ONCE / TWICE.** It rotates into the third slot
  on roughly a third of the canyons and scales with the canyon number (1 flame to canyon 13, 2
  after), so the fever is now a *goal*, not just a bonus.
- **THE SURGE GOT ITS WARNING BEAT.** The tick predicts the surface 1.25 s ahead; if it is about to
  come up past the balloon a hot floor band swells from the bottom of the frame, a chip reads
  "THE SURGE IS RISING — CLIMB" with a fill bar, and a sub-bass rumble + shake fire on a 1.5 s beat.
- **THE SURGE WAS REBUILT AS A BODY.** `surgeBodyTexture` is one 1024x256 tile now: convection
  plumes, soot lanes, a cool crust under the flame line so the surface is an EDGE, and soft fades at
  both ends so the lake dissolves into the canyon instead of being cut. A new `surgeMassTexture`
  gives the under-body a softly-ended dark mass. The crest is pulled to 90% to stay inside the fade.
- **THE SIPHON GOT A VOICE AND A GAUGE.** A cold two-oscillator hum every 0.42 s while it latches,
  a burst on the scorch, and a real HUD plate — "SIPHON LATCHED — HOLD SPACE", which changes to
  "KEEP BURNING" / "IT IS COOKING — HOLD IT" as the burn fills.
- **ONE HEART LEFT IS NOW LOUD**: a breathing red vignette and a two-beat heartbeat.
- **Plumbing**: `AU.inflame / surgeWarn / siphon / siphonPop / heart`, `P.fever/feverT/inflame/
  inflames` reset on every start AND every new drift leg, all four HUD elements hidden outside
  play, the start screen explains INFLAME, the end card prints "INFLAME x2".

### Still weak — start the next round here
- **INFLAME HAS NEVER BEEN BALANCED BY PLAY.** The numbers are reasoned, not flown: canyon 1 fills
  on embers + its one gate, but the autopilot lit a flame inside ~12 s on canyons 24/25 and I never
  played a human run. The 0.045/s decay and the 9 s length are guesses.
- **THE FEVER DOES NOT CHANGE THE DANGER.** It doubles score and lift, but nothing hunts you harder
  and no new hazard appears, so a smart player will farm it and then coast. It wants a *cost*.
- **THE SCORE LADDER IS GENEROUS AT THE TOP.** RANK B was reachable inside 20 s on canyon 25 with a
  x13-x16 chain and a doubled economy; `scoreTarget` needs a second pass now that `addScore` doubles.
- **THE GOLDEN GATES ARE STILL GIANT FLAT CIRCLES** and there are often four on screen at once, so a
  dense stretch reads as clutter. Owed since R27 and worse with the new density.
- **THE SIPHON IS STILL A DOODLE IN SILHOUETTE.** It has a voice and a gauge now, but at 1.5x it is
  a small pale blob against a dark canyon — the "hungry silhouette" R28 asked for is still missing.
- **THE BACKDRAFT BLOWS THE FRAME TO WHITE.** On THE RECKONING at 3.7 s the leading edge is a
  featureless white column covering the left third. Flat leading edge + too bright, owed since R27.
- **STILL OWED FROM R27/R28, ALL UNTOUCHED**: the sun dies in the cloudy canyons, the top third is a
  pale cirrus smear, the violet themes are moodier than warm, the foreground band is one hard-wired
  height, the CROWS are still smudges, the HOUND only charges head-on, the endless card on level
  select is a full-height empty panel, skins are still a text counter, the embers are still
  hard-edged diamonds.
- **A NEAR-COLLIDER CAN HID THE HERO OBJECT.** On THE DRIFT at 7 s the balloon sat behind a pale
  stone column and was half invisible — the foreground band and near boulders are drawn in front of
  the player with no fade. It needs a proximity alpha or a "you are behind this" tint.
- **NEW DEBT**: `scorch` is still forced onto any canyon with 3+ siphons, so THE RECKONING's third
  bounty is a formality and the new `flame` bounty can never appear on the three R28 canyons.
