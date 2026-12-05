# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (or the orange hazmat skip). 16 shifts + endless, 1-3 medals by
par time and two bonus contracts per shift. Round 9 added precision drops, magnet paints and a
camera that can never lose the load.

## Older rounds (summary)
* **R1** — real gantry crane, one-button SPACE loop, ground reticle, chain-combo bonus time, 8 levels,
  pause, best-kg save, level grid with stars.
* **R2** — bloom + graded finish pass, shader sky baked to PMREM IBL, open lattice girder, operator
  cab, rebuilt truck, 512 px dirt, wear/rust on all scrap.
* **R3** — content: 12 shifts each adding one idea; HAZMAT bottles + orange skip pad, fragile CRTs,
  prize brass, bulldozer patrols, telegraphed wind gusts, Endless Night.
* **R4** — yard tightened to 32 x 25 m, weight ladder, two authored bonus contracts per shift, medal
  rule, chain multiplier, held-load tag, off-screen pad arrows, Web Audio music.
* **R5** — girder fade shader, camera as an operator's eye, reticle aim readout, landing brackets,
  live contract progress.
* **R6** — killed the girder slash and its phantom shadow band, rebuilt camera framing + truck,
  matched the bay decal to the bed, fixed the unreachable 3rd star, added `DBG.auto`.
* **R7** — full art-direction pass: palette re-grade (cool shadows / warm key), cone rings replaced
  by instanced ridgelines, real plate girder, bed rim shader, hologram reticle, rebuilt magnet and
  beacon, wider scrap palette, HUD steel plates.
* **R8** — coil heat mechanic (overheat = brownout), 4 new late shifts, magnet-skin CSS, contact
  shadows / oil decals / rut paths on the dirt, endless waves.

## Round 9 (this round) — FOCUS: fun and depth

### The 10 worst problems (screenshots + a full bot playthrough of shift 1)
1. **Delivered scrap was invisible.** Every load was added at `y=1.7` — *below* the deck plate at
   `2.065` — so the truck never looked loaded at all. The progress bar was the only feedback that
   the whole game is about. This is the single worst thing in the build.
2. **The camera lost the load.** At any stow height the drum pushed the carried scrap off the top of
   the frame; you were hauling 300 kg you could not see. Fixed-distance offsets also framed empty
   dirt half the time.
3. **The difficulty curve did not exist.** A bot three-starred shift 1 with **118 s left on a 95 s
   clock** — the chain bonus (+3+n s on a 14 s window) refilled more time than a shift cost, so the
   timer went *up*. Every level after it was soft for the same reason.
4. **The end panel lied.** "★ 118 s to spare (need 16%)" — a percentage of a clock that had grown.
   No rating, no best, no sense of how well you did.
5. **The shift board overflowed the screen**: title clipped at the top, BACK button at the very
   bottom edge, 4x5 grid of tall tiles.
6. **No rewards.** Medals only unlocked the next level. The skin CSS existed from R8 but nothing
   used it — there was nothing to earn and nothing to show off.
7. **No skill in the delivery.** Anywhere over the bed paid the same, so the last metre of every
   trip was a formality. Nothing rewarded a good operator.
8. **Pop-ups printed on top of each other** ("ON TARGET +15%" straight through "+268 kg x2.12").
9. **The clock never punished you** — no countdown audio, no escalation, and the bottom of the
   screen was five competing widgets (bar / coil / care / toast / full-width hint line).
10. **260 bright white dust points** rained over the whole yard and read as snow, not hot dust.

### Fixed
- **The bed fills.** Delivered loads now land in a 3x3 grid, layer by layer, sized by kg, squashed
  and stretched as they land, cleared when the truck pulls away. Hazmat bottles stack in the skip.
  You can *see* the shift being loaded.
- **Camera rewritten as an auto-framing rig.** It collects the must-see points (drum, hanging load,
  the ground you are aiming at, the delivery bay while carrying, and half-way up the cable) and
  binary-searches the closest distance at which all of them fit inside a safe screen box. The load
  can no longer leave the frame at any cable length or yard position, and the shot tightens on a
  heavy carry and opens up when the yard is empty.
- **Curve rebuilt from measurements.** Chain no longer buys time (it buys the kg multiplier + a
  bigger show) and quarter milestones buy +40 kg instead of +1.5 s, so the clock only ever counts
  DOWN. I then measured the bot's real hauling rate per shift — ~40 kg/s on shift 1 (110 kg drums)
  up to ~168 kg/s on shift 14 (520 kg steel coils) — and rebuilt all 16 targets from
  `rate x clock x 0.65…0.80`. Shift 1 is now 1900 kg on a 74 s clock and the bot wins it with 26 s
  left (par 22) instead of +118; shift 10 measured 131 kg/s and shift 14 168 kg/s.
- **Medal rule + rating.** Par = 30% of the shift clock, left in the bank. Panel now prints
  FAST SHIFT with the real seconds, a **RATING S/A/B/C** from speed + bullseyes, bullseye count,
  best chain and NEW BEST.
- **Precision drops (new skill).** A gold bullseye ring is painted at the centre of every bay.
  Dead centre = **+30% kg, +1.5 s, confetti, hit-stop, chime**; on target = +15%. The prompt tells
  you live ("★ BULLSEYE! +30%"), the ring flares as you enter it, and a new contract
  (THREE BULLSEYE DROPS) pays a medal on three shifts.
- **Rewards.** Five magnet paints (Yard Orange → Foreman Gold → Hazmat Red → Coolant Teal →
  Midnight) unlocked at 0/6/15/27/39 medals, chosen on the shift board and applied to the real
  magnet material. Shift board re-laid out 6x3 so it fits, scrolls if not, and shows best kg.
- **HUD decluttered**: control legend moved to a small dim corner block, pop-ups auto-stack, and a
  Web Audio clock tick starts in the last ten seconds on top of the existing red vignette.
- **Cinematic end shot**: on win/lose the camera leaves the play rig and orbits the loaded truck as
  it pulls away, instead of ending up inside the tailgate.
- Camera elevation raised to 48° after a screenshot showed the bridge girder (which rides directly
  above the magnet) laying a brown beam straight across the middle of every frame.
- Delivered lumps use the real scrap colour (they were cream bread loaves), ambient dust cut to 150
  warm low-hanging motes. Zero console errors; `DBG.auto` still plays a shift end to end.

## Still weak (honest, for round 10)
- **The curve is calibrated to a bot, not to a human.** I have no human playtest. Shift 1: the bot
  finishes with 26 s spare, so a player 60% of its speed barely makes it — that may be too brutal for
  a tutorial shift, or exactly right. Mid-ladder rates (shifts 2-9, 11-13) are **interpolated, not
  measured**; a couple of them are certainly off by ±30%. Measure those and retune.
- **The yard is still procedurally scattered.** Six random mounds per shift; no authored layouts, no
  reason to learn a yard. Two or three hand-placed layouts per shift would add real mastery.
- **The girder still crosses the frame** on close shots and reads as a brown beam rather than steel
  when the camera is under it.
- **No hit-stop / slow-mo on the final load**, and the win has no truck-pulls-away beat beyond the
  camera move — the celebration is mostly confetti + a panel.
- **Music is still one 4-bar loop**; it does not react to the clock, the chain or the heat.
- **Touch / gamepad**: still keyboard only.
- **The finish pass is still doing a lot of the art direction**, and there are no contact shadows
  under the carried load, so heavy scrap floats a little.
