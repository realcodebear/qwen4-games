# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**TWENTY-SIX** paper-cut canyons PLUS an endless mode, **THE DRIFT** — short **LEGS** (~620 m).
Fly the stone, ride the thermals, scoop embers, thread the golden gates, dodge windmills / fire
vents / wisps / crows / kiln fireballs / dust devils / cinder rain / THE BACKDRAFT / THE ARC /
THE CRUSH / THE CINDER HOUND / THE MAW, **COOK THE LANTERN SIPHONS**, **ride above THE SURGE**,
grab the caged lanterns, and light the beacon. **Three BOUNTIES per canyon** = the stars, a letter
rank (D->S, live in the HUD), a best score per canyon, 6 balloon skins, endless best distance.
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

---

## Round 28 (this round) — NEW CONTENT: two new hazards, three new canyons

### The 10 problems I saw (16 screenshots)
1. **NO NEW IDEA IN NINE ROUNDS.** Twenty-three canyons and every one is "dodge a shape". Nothing
   since R23 changed *how* you play.
2. **THE BURNER WAS ONLY EVER A LIFT.** Twenty-seven rounds of "hold to go up". Fire was never the
   answer to anything but gravity.
3. **THE CORRIDOR WAS FIXED FOREVER.** Nothing in the game has ever changed the shape of the
   playable *space* while you were inside it.
4. **THE DRIFT'S LATE POOL WAS BROKEN.** `POOL[10]`/`POOL[11]` named `'maub'`, which has no branch
   in the drift generator — two legs quietly dropped a hazard family and the last legs were the
   easiest part of the run.
5. **A MIX-TABLE TYPO KILLS A CANYON.** `beat[kind](x,k)` is called blind; a misspelt name in a
   26-row table throws inside `buildCourse` and the level dies on load.
6. **THE CANYON COUNT WAS HARDCODED IN THREE PLACES** (the title card, the numeral array), so
   adding levels silently lies.
7. **LEVEL SELECT ALWAYS OPENED AT THE TOP** of a 26-card column; after any progress you had to
   hunt for your own place in a list three screens long.
8. **NEW HAZARDS NEED A SILHOUETTE BUDGET.** The first cut of the siphon was a 2.6-unit teal blob at
   1:1 — the exact "unreadable smudge" failure R25 recorded for the HOUND and the CROWS.
9. **THE FIRST CUT OF THE SURGE WHITE-OUT THE FRAME.** `fireWallTexture` is feathered on all four
   edges, so stretched over a 20-unit lake the body vanished while the additive haze and a
   190-intensity light blew the lower frame to white. Unreadable *because* it was too bright.
10. **A BREATHING FLOOR CAN BURY THE REWARD.** Beats know nothing about the lake next door; a
    `mid`-height ember inside a surge stretch is simply unreachable when the lake is full. No
    fairness rule existed for a *time-varying* obstacle.

### What changed (all new, nothing old removed)
- **THE LANTERN SIPHON — the first offensive verb in the game.** A cold paper jelly (bell + ribs +
  six ribbons + a cyan lantern in its belly, ink-outlined, flown at 1.5x so it silhouettes). NOT
  lethal: it homes on your altitude, LATCHES onto the envelope and DRINKS your burner — heat out,
  lift gone, you sink. The answer is to **hold the burner on it** (or VENT to shake it loose) for
  ~1.1 s: it swells, the lantern goes white, it bursts for +240..540, a chain bump and a third of
  your heat back. It lets go after 9.5 s, so a latch is never a death sentence.
- **THE SURGE — the corridor moves for the first time.** A lake of fire that BREATHES through a
  stretch of canyon on a slow cosine. New `surgeBodyTexture` (hot at the flame line, dark mass
  below) + `surgeCrestTexture` (a row of tongues), a dark under-body so it reads as weight, a crest
  light that lifts the canyon, boiling sparks and smoke off the surface. Skim the line and it pays
  `ON THE FLAME LINE`; touch it and it is `THE FIRE SURGE`.
- **THREE NEW CANYONS**: 24 **SIPHON REEF** (one slow specimen at 74 m teaches it), 25 **THE SURGE**
  (a slow wide breath at 58-170 m, the gate stranded above it), 26 **THE RECKONING** (720 m — pack,
  void, siphons, surge and the wall, backdraft from 62%).
- **SEVEN NEW BEATS** (`siphb`, `siphpair`, `siphmill`, `siphreef`, `surgeb`, `surgegate`,
  `surgemill`) and **SEVEN NEW DRIFT BEATS**; the drift pool now runs to **fifteen** legs
  (`the siphon reef`, `THE SURGE`, `the reckoning`) and the broken `'maub'` entries are fixed.
- **TWO NEW BOUNTIES**: `SCORCH THREE SIPHONS` (live counter) and `NEVER TOUCH THE FLAME LINE`
  (fail-only, judged at the beacon like FIREBREAK). Canyons are auto-matched to them.
- **FAIRSSES**: surges may never overlap (two out-of-phase lakes used to stack into an unreadable
  step); every ember, gate and lantern inside a surge stretch is lifted above the maximum flame
  line, so the safe lane is always the reward lane; the beat dispatcher falls back to `gate`
  instead of throwing on a bad table entry.
- **PLUMBING**: 26 canyons in the title card and the numeral array, `P.siphonsBurned`/`P.surgeHits`,
  full siphon/surge reset on restart AND on a new drift leg, teaching toasts on canyons 24-25,
  level select opens scrolled to the next canyon you have not flown.

### Still weak — start the next round here
- **THE SIPHON IS STILL A DOODLE.** It reads now, but it looks friendly and the only thing that
  makes it a threat is a toast. It wants a hungry silhouette and a real "being drained" HUD gauge —
  the burn progress is told only by the lantern swelling, which is far too subtle.
- **THE SURGE HAS NO WARNING BEAT AND NO SOUND.** Lethal the instant the surface crosses you; the
  only tell is the surface. It wants a floor glow + rumble + HUD stripe ~1.2 s ahead, and an audio
  bed (the hound and the maw both got one; this is the most obvious gap in the game).
- **AT FULL BREATH THE SURGE ERASES THE WORLD.** The lake body is opaque enough to hide the valley
  floor and any boulder inside it — it should be ~30% transparent near the top.
- **THE NEW BEATS HAVE NEVER BEEN FLOWN.** Verified by teleport + `#all`, not by playing. The
  `surgegate` (gate at `ceiling-8.5`, lake max `ceiling-8.5`) is tight by construction.
- **STILL OWED FROM R27, ALL UNTOUCHED**: the sun dies in the cloudy canyons, the top third is still
  a pale cirrus smear, the violet themes are moodier than warm, the foreground band is one hard-wired
  height, the golden gates are still flat circles, the CROWS are still smudges, the HOUND only
  charges head-on, the endless card on level select is a full-height empty panel, skins are still a
  text counter, the embers are still hard-edged diamonds, the backdraft has a flat leading edge.
- **NEW DEBT**: `scorch` is offered on any canyon with 3+ siphons, which makes THE RECKONING's third
  bounty a formality rather than a choice; and the siphon borrows `AU.hum` instead of having a voice.
