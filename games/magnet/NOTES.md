# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (or the orange hazmat skip). 20 shifts + endless, 1-3 medals by
par time and two bonus contracts per shift.

## Older rounds (summary)
* **R1-R3** — real gantry + one-button loop, bloom/IBL/cab, 12 shifts each adding an idea
  (hazmat skip, fragile CRTs, prize brass, bulldozers, wind gusts, Endless Night).
* **R4-R5** — yard tightened, weight ladder, authored contracts, medal rule, chain multiplier,
  held-load tag, off-screen pad arrows, Web Audio music, girder fade shader, live contracts.
* **R6-R7** — camera framing fixes, 3rd-star bug, art direction pass (palette, plate girder,
  bed rim shader, hologram reticle, HUD plates).
* **R8** — coil heat mechanic, 4 late shifts, magnet skins, contact shadows / oil decals / ruts.
* **R9** — precision bullseye drops, auto-framing camera, curve rebuilt, medal rating, HUD declutter.
* **R10-R11** — the bed fills with real scrap clones, camera tight on the load, footprint-tested
  edge arrows, win/lose push-in, keyboard-drivable screens, bullseye ring == scoring ellipse,
  slow-mo + hit-stop on the final load.
* **R12** — art direction: bed lamp rebuilt as a pool, lighting re-rigged (hot key, cool sky fill),
  scrap palette lifted, the camera solver replaced by a hand-authored rig, horizon in frame,
  ridge/fog pulled back, blue rim light deleted, win shot rewritten over the loaded bed.

## Round 13 (this round) — FOCUS: NEW CONTENT

### The 10 worst problems (menu, first seconds, every control, mid-game, win, lose)
1. **The yard never changed.** 16 shifts of the same piles, same crane, same truck; the only new
   thing after shift 12 was a number. No new threat, no new space, nothing to learn.
2. **No enemy of any kind.** The bulldozer is a slow obstacle in two lanes; nothing ever races you,
   takes anything from you, or reacts to what you do.
3. **The through road was scenery.** Rails existed in the sky-line only — no track in the working
   area, nothing moving through it, so half the yard had no rule.
4. **The camera parked INSIDE the gantry at the bay.** Shot 3 of a normal bot run: the plate girder,
   the legs and the cab filled the frame and hid the truck bed — the thing you were aiming at.
5. **The plate girder was a rust slab through the upper third** of most frames (carried over from R12).
6. **Contract labels were truncated** in the chip column ("OUT-HAUL THE GR…"), and the new race bar
   first shipped with its two labels butting together.
7. **The rival rate was unmeasured** — the first Grubber build hauled 810 kg in 13 s (62 kg/s), which
   beats a good human and makes the contract a lie.
8. **Endless showed the wrong shift name** on the pause card ("FIRST DAY" during ENDLESS NIGHT).
9. **20 levels vs 16 saved slots** — the star/best arrays were hard-length 16, so new shifts would
   have written past the end of the save.
10. **Nothing in the HUD told you the yard had changed** — no banner, no chip, no briefing line for
    a new threat, so new content would have been invisible until it killed you.

### Added (the content)
- **THE THROUGH ROAD + THE SHUNTER** — a real 120 m track with ballast, sleepers and two-rail steel
  now runs down the middle of the working yard (x = -4.5), so almost every trip crosses it. Every
  15 s a **freight train** (loco + three scrap-filled hoppers, wheels, buffer lamps, headlight)
  comes through at 19 m/s: 2.6 s of telegraph with a red banner, flashing crossing lamps at both
  ends of the yard, a red point light and a double horn. A hit costs 3 s, kills the chain, tears the
  load off the magnet, and throws sparks, dust and a ring wave. It also **shoves loose scrap out of
  the lane and launches it**, so the piles literally move during a shift.
- **THE GRUBBER — a rival crew.** A purple gantry with its own trolley, cable, magnet, hopper and
  amber-violet beacon works the far bay behind you. It picks a piece of plain ferrous scrap, drives
  over, drops its cable, **steals the piece off the yard for good** (with a purple sparkle burst),
  hauls it to its own hopper and dumps it (dust burst + ring + thud). A permanent HUD chip shows a
  live **YOU vs GRUBBER race bar**; its haul is capped at 140-270 kg per load and ~30 kg/s overall,
  so a competent player (50-70 kg/s) always sees themselves ahead.
- **4 new shifts, each built on a new threat:** 17 TRACK WORKER (train + dozer), 18 RIVAL CREW
  (rival + gusts + CRTs), 19 NIGHT SHUNTER (train + coil heat + coils + hazmat), 20 DEADLOCK
  (train + rival + dozers + everything). Save arrays widened to 20; the level grid, medals counter
  (60) and unlock chain all follow.
- **2 new contracts:** CLEAR LINE (never caught by the shunter) and BEAT RIVAL (out-haul the
  Grubber), both "hold" style so they are only judged at the whistle, both with live progress text.
- Briefing card, level-select cards and the pause card all name the new threats.

### Fixed
- **Bay camera.** The rig now swings from the low -X angle to a higher three-quarter angle over the
  open side of the yard as the hook approaches the truck (and pulls back 4.5 m with it), so the bed
  is the subject instead of the crane's own legs. Verified on a 44 s bot run of shift 17.
- **Girder fade** doubled (1.5-4.6 m → 1.5-9.5 m) — it no longer slashes the frame.
- Race-bar labels get their own flex column; 'OUT-HAUL THE GRUBBER' shortened; pause card uses the
  live level name.

## Still weak (honest, for round 14)
- **The train is a wall, not a puzzle.** It is pure timing — you either are off the track or you are
  not. It should have a scheduled pattern the player can learn (visible timetable, longer gaps after
  it passes you, wagons you can ride/grab from), and the horn should come from the direction it is
  actually coming from.
- **The Grubber is scripted, not reactive.** It never speeds up when you are ahead, never steals a
  prize/hazmat piece, and its hopper does not visibly fill. It should feel like an opponent.
- **No new scrap types.** 20 shifts still haul the same 9 meshes; new threats but no new payloads.
- **The delivered pile is still dim** inside the bed and the scrap wear map is still muddy.
- **HUD is still assembled parts**: 4 top plates, a contract column, a bottom bar + prompt + legend.
  One clustered console would read as designed.
- **No touch / gamepad.** Keyboard only.
- **The sky is still a 15% strip** and the ground still has no authored landmarks per shift.
- **Curve is still calibrated to a bot**, and the four new shifts (17-20) have never been three-
  starred by a human — their targets are guesses off the old ladder.
