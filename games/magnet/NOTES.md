# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (the orange hazmat skip, or the FLATBED deck at x1.6). 22 shifts +
endless, 1-3 medals by par time and two bonus contracts per shift.

## Older rounds (summary)
* **R1-R5** — real gantry + one-button loop, bloom/IBL/cab, 12 shifts each adding an idea, yard
  tightened, weight ladder, authored contracts, medal rule, chain multiplier, off-screen arrows.
* **R6-R9** — camera framing, art direction, coil heat + magnet skins, precision bullseye drops, HUD declutter.
* **R10-R12** — the bed fills with real scrap clones, tight camera on the load, slow-mo + hit-stop,
  lighting re-rig, hand-authored camera rig.
* **R13-R14** — the through road + the SHUNTER train, the GRUBBER rival crew, 4 new shifts, a
  published timetable, copper x2 payloads and jammer magnets that drag the gantry.
* **R15-R16** — one left-rail console, X-RAY crane, 8 look presets, authored stacking heaps, a REAL
  working limit (hazard border + buffer posts + rebound), cool floor / warm scrap.
* **R17** — the light rig was measured instead of guessed (the bleach-pink image is gone), the grade
  became one deliberate pass, the floor got macro structure, the scrap got a colour identity per
  family, the magnet became the brightest steel in the yard.

## Round 18 (this round) — FOCUS: NEW CONTENT (and a game-breaking bug found on the way in)

### The 10 worst problems I found at the start of the round
1. **THE GAME COULD NOT BE DRIVEN — SINCE ROUND 16.** In `stepPhysics`, the working-limit block read
   `if(clamped!==unclamped){…wall fx…; else G.bx=nb;}`. That `else` binds to the INNER speed check,
   so on an ordinary frame — 99% of frames — **the gantry position was never written**. WASD built
   velocity to 12 m/s and the machine stood still. Every one of the 20 shifts was unplayable, and the
   built-in autopilot had been silently failing for two rounds (0 kg delivered in 45 s on shift 1),
   which is why "verified end-to-end" in R16/R17 notes was never actually true.
2. **THE SWING WAS AN EXPLOSION.** The trolley pumped `acc*0.85` = 69 m/s² of lateral shove into a
   5.7 m cable, so at full throttle the magnet swung out to HORIZONTAL and the vertical velocity ran
   away to 30+ m/s. Combined with (1) the wall event also re-fired every 0.35 s and fed it more.
3. **THE FLOOR READ AS WOODEN DECKING.** 26 long bezier "wheel ruts" + 16 more tyre ruts at alpha .26
   on a 19 m tile, repeated 26x: the eye locked onto the repeat and the yard became a plank floor.
   This was the single most visible thing in every screenshot of the last four rounds.
4. **THE TITLE SCREEN WAS A PHOTOGRAPH OF EMPTY DIRT.** Ten scattered pieces and no heaps: the pitch
   ("a scrapyard magnet crane") was not in the picture.
5. **TWO DELIVERY BAYS, BOTH STATIC.** Every shift was the same fixed route repeated thirty times.
   There was no new *decision* in the game after round 14 — only new threats to dodge.
6. **THE LOAD PLATE WAS TRUNCATED** to "ON THE MA…" whenever wind and the skip shared the rail.
7. **The diagnostic hooks I needed did not exist** — no way to see `keys`, gantry velocity or
   pendulum velocity from the shot tool, which is exactly how bug (1) hid for two rounds.
8. **The HUD chips stack in the top middle** with no rule about what order they appear in.
9. Everything R17 left on its own "still weak" list (title shot height, warm-only day look, smooth
   spoil heaps, plastic truck, ghost fade, briefing card over the drop zone, no touch).
10. **The end-of-shift beauty shot frames a bed that is nearly empty** for 1900 kg of delivered scrap.

### Changed
- **THE GANTRY MOVES AGAIN (problem 1).** The limit block was rewritten with an explicit
  `hitX/hitZ` test and an unconditional `else G.bx=nx`. Verified: the gantry now travels the full
  -23 → 14.3 m run and the autopilot wins shift 1 in 30 s (it managed 0 kg in 45 s before).
- **THE SWING IS A SWING (2).** Pump cut to `acc*0.17` (a believable 20-25° at full throttle), cable
  damping tightened, and a hard 13 m/s ceiling on the pendulum velocity. Hitting a buffer now coasts
  into it instead of buzzing.
- **NEW CONTENT — THE FLATBED.** A teal-cab flatbed ROLLS INTO the yard on a published cycle
  (14 s first, then 17-26 s), parks for 9 s in the west apron with a flashing beacon, a cyan landing
  frame, a bullseye ring that rides the deck, and then pulls out. Its deck pays **x1.6** on top of the
  chain and the bullseye, +2 s of clock, and it fills with real clones of what you put on it. It is a
  smaller, moving, off-route target, so "the safe bed or the fast money" is now a real decision every
  few seconds. Nothing is stacked in its apron. There is a cyan timetable chip under the shunter one,
  the briefing card mentions it, the contract list has a new **FLATBED FREIGHT — 3 LOADS** goal, and
  the autopilot chases it so the whole thing is testable.
- **TWO NEW SHIFTS (21 Flatbed Run, 22 Night Freight)** built around it; Night Freight is the last
  shift of the campaign and carries every system at once (shunter + flatbed + rival + coil + hazmat +
  jammers + copper + superloads). Endless Night now runs the flatbed too. The level grid, medal total
  (66) and save arrays all follow `LEVELS.length` automatically.
- **THE FLOOR IS DIRT AGAIN (3).** The ruts are four short, broken, low-contrast scuffs and the
  vacated space is 70 irregular mid-frequency mottles with no direction to them. No repeat is
  legible at play distance any more.
- **THE TITLE YARD IS DRESSED (4).** Five authored heaps (axle / drum / fridge / engine / door) on
  their own mounds plus a scatter of loose pieces, instead of ten floating objects on bare dirt.
- **HUD (6):** the second rail row now has a 1.55 / 0.95 / 1.0 column split so the load plate is the
  widest of the three and never truncates.
- **DEBUG (7):** `window.DBG.dbgkeys()` reports keys, gantry velocity/position, flatbed state and
  pendulum state — this is what found bug (1) and it stays in.

### Verified
`node shot.mjs` over the menu, the level select (22 shifts), a full autopiloted shift 1 (WIN, 3 stars),
shift 21 and 22 with the flatbed + shunter + rival live, a forced loss panel. **Zero console errors
on every run.** The flatbed arrives, parks, pays x1.6, stacks clones and leaves; the contract ticks.

## Still weak (honest, for round 19)
- **THE CAMERAS ARE NOW THE WORST THING IN THE GAME.** With the gantry actually moving (it never
  moved in R16-R17, so nobody saw this), the play rig regularly parks the girder as a fat brown slab
  straight across the middle of the frame, and at the bay the camera sits inside the scrap heaps.
  The fit is computed on the magnet + load, but nothing keeps the BRIDGE and the runway out of the
  space between lens and hook. This is the next round's headline fix.
- **THE LADDER IS NO LONGER MEASURED.** R9 tuned every target against a bot that could not drive.
  A working gantry hauls ~2x faster, so shifts 1-8 are probably 2-3 stars for free. Every target,
  time and par needs re-measuring with the autopilot on a drivable yard — I only authored the two
  new shifts, I did not re-tune the old twenty.
- **The floating score pop-ups still collide.** "CONTRACT DONE — 6 LOADS" and "BULLSEYE +30%" spawn
  at the same world point and stack into unreadable soup. They need a lane/offset queue.
- **The end-of-shift bed still looks half empty** for a full target: one clone per LOAD, so a
  9-load shift shows 9 pieces in a 30-slot bed. The clone scale should follow kg, not load count.
- Everything R17 listed and R18 did not touch: the title shot is still too high, the golden-hour look
  is still warm-dominant, the spoil heaps are still smooth dunes, the truck is still a plastic red
  box, the ghost crane still fades the whole machine, the briefing card still sits over the drop zone
  for ~3 s, and there is still no touch / gamepad input.
