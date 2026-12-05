# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
Fifteen paper-cut canyons PLUS an endless mode, **THE DRIFT**. Fly the stone, ride the thermals,
scoop embers, thread the golden gates, dodge windmills / fire vents / wisps / carrion crows /
kiln fireballs / dust devils, and light the beacon. 3 stars + a letter rank + a best score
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
- **R7** — art direction round: stone fBm texture, cool accent light rig, 3-layer aerial perspective,
  the balloon rebuilt (lathe profile, gores, crown, cables, burner, flame), sky de-striped.
- **R8** — new content round: crow flocks, kiln statues + fireballs, dust devils; 4 new canyons (15
  total); **THE DRIFT** endless mode; deaths now name themselves; hazard voices; fairer openings.

## Round 9 (this round) — READABILITY + JUICE PASS

### The 10 worst problems, all seen in screenshots
1. **The pickup / crash ring VFX was a screen-filling smudge.** `RingGeometry(0.84,1.0)` scaled to
   radius 8.5-26 units, additive, on top of light sandstone = a pale translucent disc across a third
   of the frame, fired on *every ember*. It read as a dirty lens, not as a shockwave.
2. **The valley floor ate the bottom third of every shot.** A flat, brightly lit tan plane plus a
   camera that would sink to `groundY+3.4` meant the lower 35-45% of the frame was empty mud.
3. **All the important text sat on top of the play area.** The level name, the death cause and every
   leg announcement were a 42 px headline dead-centre at 40% height, directly over the balloon and
   the next obstacle — exactly when you needed to see them.
4. **The HUD was six generic dark chips stacked top-left**, and on canyon 15 the panel grew so wide
   that it ran underneath the progress bar and clipped the gate counter.
5. **The gates counter read like a requirement** (`0 / 11 GATES`) when gates are only a bonus. Players
   were chasing hoops instead of the beacon.
6. **Nothing told you what score to beat.** `save.hs` (best score per canyon) existed and was written
   but was never shown during a run, so the score chip had no target and no reason to push.
7. **The combo multiplier had no visible window.** `P.comboT` ran for 3.2 s and then silently reset;
   the `x3` chip gave no hint that it was about to expire.
8. **The loss panel never said what killed you**, even though `P.lastHit` was set on every crash and
   toasted in red. R8 fixed the toast and forgot the panel.
9. **Ember targets were too greedy for a 1-3 minute level.** `need = 78% of embers`, clamped to 26,
   so canyon 13 asked for 16 embers in 56 s on top of dodging kilns.
10. **The camera framed too tight** (`ceiling+1.6`), so the corridor filled the frame edge to edge and
    there was no sky margin above the cloud deck to read the hazard spacing against.

### What changed
- **Rings rebuilt**: `RingGeometry(0.90,1.0)` (a thin band, not a disc), opacity ramp to 0.95, and
  every call site retuned to a readable size — ember 8.5→3.0, gate `r*3.4`→`r*1.7`, crash 11→4.6,
  relocate 9→3.8, drift leg 14→5.0, kiln/fireball 9-10→4.2-4.6, beacon 22-26→13-17.
- **New `#floorshade`**: a permanent 42%-tall gradient over the bottom of the frame, and the camera's
  floor clamp raised from `groundY+3.4` to `groundY+8.0` so the lane, not the ground, owns the frame.
- **Toasts moved into a band at 15% height**, dropped to 27 px, given a pill background, and given
  three styles driven by the message text: `.bad` (red — every death cause), `.good` (green — embers,
  legs, best score), neutral otherwise. Nothing lands on the balloon any more.
- **HUD consolidated into one panel**: canyon name · hearts · embers · gates on a single ruled row,
  with SCORE and a new **BEST / NEW BEST / NO RECORD** chip beneath it. The best chip lights green the
  moment you pass your record, which turns every run into a race against yourself.
- **The flight bar moved to the bottom edge** (above the hint strip). It no longer collides with the
  HUD panel on the long canyon names, and the bottom band was empty anyway.
- **Gates are labelled as what they are** — a bare `◎ 0 / 7` bonus counter, no "GATES" wording.
- **Combo window is visible**: a 96 px draining bar now sits under the `xN` chip.
- **The loss panel names the killer** (`LAST HIT: A KILN FIREBALL`) and shows the ember count.
- **Crash toasts now say how many hearts are left** (`A MILL BLADE · 2 LEFT`).
- **Camera pulled back**: the corridor fit is `ceiling+4.6` instead of `ceiling+1.6`, so there is sky
  margin above the deck and the hazard spacing is readable at speed.
- **Ember targets retuned**: `need = 72% of embers`, clamped to 5-16 (was 78%, clamped 6-26).

### Verified this round
Start screen, canyon 1 open / mid / close pass, canyon 7, canyon 10, canyon 13, canyon 15, THE DRIFT
HUD, the win panel (3 stars, rank, best score) and the loss panel — all screenshotted and read.
**Zero console errors** on every run.

### Still weak (start the next round here — be blunt about it)
- **The bottom is better but the rocks are still mud.** The near stone is one dark umber value with
  little separation between a pillar and the wall behind it. It needs a rim light on the sunward edge
  and a cooler shadow value so hazards pop out of the background at speed.
- **No post-processing.** Still no bloom on embers / gates / beacon / fireballs, no grade, no grain.
  This is the single biggest "looks like a 2012 web game" tell left.
- **The dust devil still reads as translucent plastic** (R8 note, untouched) and **crows still read as
  bats** (R8 note, untouched). The kiln statues are still bowls on pedestals with a weak telegraph.
- **THE DRIFT is still not truly endless** — the course is generated once for 1150 m.
- **No music variation**: one pentatonic bed for every canyon and the drift.
- **The ~140 lines of dead `if(false&&idx===N)` legacy layout code are still in the file** (R7 note,
  still not deleted).
- **The difficulty curve was only tuned by number.** No playtest data beyond the dev autopilot; a
  human may still find canyon 11-15 unfair, and canyon 1-3 may be too easy to matter.
- **The floating score text (`+3 x3`) is drawn over the balloon** because it spawns at the pickup
  point, which is often right on top of the player.
