# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
Fifteen paper-cut canyons PLUS an endless mode, **THE DRIFT**. Fly the stone, ride the thermals,
scoop embers, thread the golden gates, dodge windmills / fire vents / wisps / **carrion crows** /
**kiln fireballs** / **dust devils**, and light the beacon. 3 stars + a letter rank + a best score
per canyon, 4 balloon skins and a separate endless best-distance record in localStorage.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot (prints WIN/LOSE).
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO for testing.

## Old rounds, summarised
- **R1** — was unplayable; became a real game (flight model, camera, menus, juice, HUD, skins).
- **R2** — art direction: rock system, valley floor, cloud ceiling, thermal shafts.
- **R3** — new content: fire geysers, windmills, golden gates, hunting wisps; 11 canyons; pause.
- **R4** — beat-based course generator (12 beats), parallax walls, score + rank, wind + music bed.
- **R5** — colour/contrast pass: one warm sandstone tint, fog pulled in, dry vegetation.
- **R6** — the canyon became real 3D instanced buttes; camera re-fit; capped crash setback; speed streaks.
- **R7** — art direction round: stone texture rebuilt on fBm noise, cool accent light rig, 3-layer
  aerial perspective, the far wall lowered so real sky is visible, the balloon rebuilt (lathe profile,
  gores, crown, cables, burner, flame), cloud billows tinted, sky de-striped, obstacle stone darkened.

## Round 8 (this round) — NEW CONTENT: three new hazards, four new canyons, an endless mode

### The 10 worst problems, all seen in screenshots
1. **The hazard vocabulary ran out.** Ten beats for eleven canyons meant canyons 9-11 were the same
   shapes at faster speed. Nothing new arrived after ~1/3 of the game, so there was no reason to
   keep playing. (The single biggest complaint left in R7's notes was "no reason to replay".)
2. **No mode with a different rule set.** Every level ended at a beacon; once you had the stars
   there was nothing to chase.
3. **Every hazard was static.** Geysers blink on a beat and rotors spin in place; the only moving
   enemies were wisps, which drift slowly. Nothing ever *came at you*.
4. **Death never said what killed you** (R7 note, still true). You just lost a heart.
5. **The hazards were silent** — no geyser roar, no wisp hum (R7 note, still true).
6. **Every canyon opened with its hardest beat.** The first two beats used `mix[0]`, so canyon 4
   started with bobbing boulders and canyon 10 with geysers. The autopilot lost hearts in 12 s.
7. **The dust devil's first build read as a glass wedge** — a pale translucent cone with hard
   chevrons showing the background wall straight through it, plus lit square "debris" cubes that
   looked like cardboard boxes floating in the air.
8. **The kiln statues were the size of flowerpots** next to 8 m pillars, and had no collision, so
   you flew straight through a solid stone statue.
9. **The thermal shafts are huge saturated wedges** (`w*1.25` wide, full corridor tall, additive) —
   in a canyon with `lift` beats they smear across a third of the frame.
10. **~140 lines of dead legacy layout code** behind `if(false&&idx===N)` were still in the file.

### What changed
- **Three new hazard families, all built in code:**
  - **CROW FLOCKS** (`c.crows`) — 4-7 birds in a V, one `InstancedMesh` of a swept-wing silhouette
    whose wings flap by animating the instance Y scale through zero. They circle a point, hunt your
    altitude, caw when close, and leave feather puffs. Per-bird collision, red eye-glints so they
    read against dark rock.
  - **KILN STATUES** (`c.kilns`, `c.shots`) — a stone plinth + bowl + face, scaled 1.95x, that
    charges (coals brighten, embers rise) and then lobs a **fireball** along a solved ballistic arc
    at your current altitude (`SHOT_G`, flight time from distance). A pooled `InstancedMesh` of 20
    fireballs with trails, halos, muzzle rings and a ground burst. The statue is solid stone too.
  - **DUST DEVILS** (`c.devils`) — a wandering vortex with a new `dustTexture()` (80 alpha-masked
    vertical streaks, fading at both ends), a dark inner funnel, a scuffed ring on the valley floor
    and 26 orbiting soft debris billboards. It **throws you up and drags you backwards**, and its
    core shreds the envelope.
- **A new beat for each: `flock`, `highflock`, `kiln`, `kilngate`, `devilb`, `gust`** — the last one
  finally uses the horizontal wind force that has existed unused since R4.
- **Four new canyons**: 12 CROW FLIGHT, 13 THE KILNS, 14 DUST DEVILS, 15 THE LAST ASCENT
  (everything at once, `len` 520, `speed` 10.0). 15 canyons, 45 stars.
- **NEW MODE — THE DRIFT** (`buildDriftCourse`, endless): a 1150 m procedurally generated run built
  from the whole hazard vocabulary in **6 legs of 190 m**, each leg unlocking a new family
  (arches → drifts → mills & vents → wisps & crows → kilns & devils → everything). The wind rises
  continuously (`speed = 8.4 + x/230`), distance pays score every frame, there is no beacon goal and
  no par. A toast + ring announces every leg. Best distance / best score / run count are kept in a
  separate localStorage key and shown on the level-select card and the result panel. Reachable from
  the start screen and from the level select (where it sits above the canyon grid).
- **Death now names itself**: `crash(cause)` + a `HIT_NAME` table → "THE VALLEY FLOOR", "A MILL
  BLADE", "A KILN FIREBALL", "THE CROWS", "A DUST DEVIL"… toasted in red on every hit and shown on
  the end panel's loss line.
- **Hazard voices** (all Web Audio): `caw()` (two descending sawtooth squawks), `launch()` (a
  band-passed whoosh + rising tone), `roar()` on every geyser eruption near the camera, `hum()`
  from a wisp that is hunting you, `rumble()` from a nearby dust devil.
- **Fairer openings**: the first beat of every generated canyon is now always a golden gate and the
  second a lone floor spire, whatever the canyon's mix.
- **Respawn and the dev autopilot both learned about the new hazards** (`clearOf` rejects crow
  flocks, devil columns and kiln plinths; `AUTO.clear`/`badAt` avoid them) so an auto-lift never
  drops you back into the thing that killed you.
- Small fixes found while testing: the drift score was printing 17 digits (`Math.round` in the HUD),
  the drift hint read `undefined` (ENDLESS had no `tip`), the drift progress bar was showing
  checkpoint ticks from a different coordinate system (ticks are skipped in drift mode), the par
  chip and the beacon icon are hidden in drift mode, and R / RETRY now restart the drift as a drift.

### Verified this round
All 15 canyons + the drift generate and play with **zero console errors**; the dev autopilot flew
canyon 12; win panel (canyon 15), drift loss panel, drift HUD, death-cause toast, level select with
the endless card and the three-button start screen were all screenshotted and read.

### Still weak (start the next round here — be blunt about it)
- **The dust devil still reads as translucent plastic**, not sand. The cone is a smooth cylinder; it
  needs a helical/undulating silhouette (a lathe with a wavy profile, or 3 stacked cones offset in
  x), a darker core, and far more debris. This is the weakest new asset.
- **Crows read as bats.** The silhouette has no body or head, and the wings flap symmetrically. A
  small body blob + a beak + asymmetric flap phase per bird would fix it.
- **Kilns look like stone bowls on pedestals**, not statues. No head, no arms, no carved detail, and
  the charge telegraph is easy to miss at speed — it needs a visible ground-level warning line or a
  bright arc preview.
- **Thermal / storm shafts (problem 9) were NOT fixed this round.** They are still 15-unit-wide
  additive wedges that swamp a third of the frame in `lift`-heavy canyons.
- **The bottom half of the frame is still muddy** (R7 note, untouched): flat tan floor, few details.
- **No post-processing** — no bloom on embers/gates/beacon/fireballs, no grade, no grain.
- **The HUD was not touched** and is still six generic dark chips stacked top-left.
- **THE DRIFT is not truly endless**: the course is generated once for 1150 m and winning there is
  the (rare) "reach the horizon" ending. A real infinite runner would need streaming geometry.
- **No music variation** — one pentatonic bed for every canyon and the drift.
- **The ~140 lines of dead `if(false&&idx===N)` legacy layout code are still in the file** (problem
  10 — not deleted this round; the file is now ~3600 lines and this is the last easy cleanup left).
