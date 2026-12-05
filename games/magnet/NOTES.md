# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (the orange hazmat skip, or the FLATBED deck). 22 shifts + endless,
1-3 medals by par time and two bonus contracts per shift, plus a SCORE and an S/A/B/C operator
rating with a saved record per shift.

## Older rounds (summary)
* **R1-R5** — real gantry + one-button loop, bloom/IBL/cab, 12 shifts each adding an idea, yard
  tightened, weight ladder, authored contracts, medal rule, chain multiplier, off-screen arrows.
* **R6-R9** — camera framing, art direction, coil heat + magnet skins, precision bullseye drops.
* **R7-R12** — the bed fills with real scrap clones, tight camera on the load, slow-mo + hit-stop,
  lighting re-rig, hand-authored camera rig, HUD declutter.
* **R13-R14** — the through road + the SHUNTER train, the GRUBBER rival crew, 4 new shifts, a
  published timetable, copper x2 payloads and jammer magnets that drag the gantry.
* **R15-R16** — one left-rail console, X-RAY crane, 8 look presets, a REAL working limit (hazard
  border + buffer posts + rebound), cool floor / warm scrap.
* **R17** — the light rig measured instead of guessed; one deliberate grade; floor macro structure;
  scrap colour identity per family.
* **R18** — THE GANTRY MOVED AGAIN; the FLATBED mobile bay (x1.6 pay) + shifts 21-22; `window.DBG`.
* **R19** — THE SHOT SOLVED: a measured FIT + RECENTRE rig, a REAL SCORE with an operator rating
  and saved records, the medal ladder re-measured, pop-up lanes + hard outlines.
* **R20** — the lens backed off and unpinned, a `camWide` idle wide shot, fog pulled to 62 m, two
  instanced debris fields + containers outside the fence, the load tag clamped.
* **R21** — bugs/controls/camera round: the payoff shot was dead code for four rounds and was
  rewritten where it executes; camDist is authored per job (14.8-23.2) instead of pinned at 17.0;
  the shift opens on a 1.15 s fly-in; the truck flares were killed; the rope is visible; the
  weight ladder is scaled by kg; the briefing card yields to a key press.

## Round 22 (this round) — FOCUS: VISUAL QUALITY + ART DIRECTION

### The 10 worst problems I saw (from 16 screenshots: title, board, intro, drop, haul, bay, drive,
### win, night shift 11, plus three autopilot playthroughs)
1. **THE RIDGE RING WAS STILL PURPLE POTATOES.** Eleven rounds of re-tuning instanced icosahedra at
   215-300 m; every variant was ugly (black torn paper, bright pyramids, smooth violet blobs) and
   they filled the top of every frame.
2. **THE TITLE SCREEN WAS A SURVEY FLIGHT.** The menu lens sat at 17.5 m looking down at the deck
   centre: no sky, no horizon, the gantry cut off by the top edge, the whole yard a brown rectangle
   behind a panel. The pitch picture had never once been on screen.
3. **THE SCORE WAS A LABEL.** 11 px of text crammed to the right of the tonnage bar — in a game whose
   entire loop is "beat that number".
4. **THE CONTROL LEGEND WAS DEBUG OUTPUT.** A slab of 11 px uppercase text in a translucent box.
5. **THE YARD HAD NO LIGHTS OF ITS OWN.** Twenty-one rounds of measured light rigs and not one mast,
   lamp or pool of sodium: no vertical structure, no practicals, and the night look had nothing to
   sell.
6. **EVERY UNDERSIDE WAS A BLACK SLAB.** The bridge girder, the trolley skirt and the chassis were
   lit by nothing, so the top 15% of the frame was a hard-edged black band in every single shot.
7. **SHADOWS WERE MAUVE.** Sky bounce 0x7ea6de + a grey ambient meant the gantry's shadow across the
   dirt was a flat violet wedge with a straight edge — the most obviously "rendered" thing in the
   game (still visible bottom-left of the title shot).
8. **THE AIR WAS VACUUM.** 150 dust motes at 0.03-0.10 world size are invisible at play distance;
   golden hour had no atmosphere in it at all.
9. **THE GRADE WAS BLEACH.** Contrast 1.14 / saturation +0.24 left one warm monochrome; nothing in
   the yard had a colour of its own against the dirt.
10. **THE GRAB POPUP PRINTED THE SAME "70 kg" AS THE LOAD TAG**, so two identical labels overlapped
    over the magnet for a second on every lift.

### Changed
- **THE HORIZON IS A HEIGHTFIELD BAND, NOT A RING OF OBJECTS (1).** Deleted the instanced lumps.
  `horizonBand()` builds three closed ribbons (168 / 246 / 340 m, 256 segments) whose top edge is a
  sum of six periodic sines — a real ridge line with peaks and cols — unlit, with a vertex gradient
  that hazes the base into the plain, and a tint computed FROM the current LOOK (each band pulls more
  zenith colour and loses more value the further out it is). The ground plane went 500 -> 900 m so
  nothing hangs under them. Fog now starts at 58 m and is gone by 215 m, so the flat sheet between
  the fence and the horizon reads as haze instead of brown.
- **THE TITLE IS A PICTURE NOW (2).** Low three-quarter on the sunlit side at 9.6 m, pitched down ~5°:
  the horizon band across the top third, the gantry bridge crossing the upper third, the loaded-bed
  truck on the right third, the magnet swinging through the middle, one metre of drift.
- **THE PAYOUT READOUT (3).** New console plate: a machined bezel, a 25 px tabular total, the shift
  record beside it and a graded badge that turns blue / gold / white-hot at B / A / S. The tonnage
  bar keeps the kilos and the record; the score is no longer a footnote.
- **KEYCAPS (4).** The legend is four rows of raised amber keycaps with the words beside them.
- **SIX FLOODLIGHT MASTS (5).** Around the perimeter: mast, braced legs, a three-lamp bank facing
  the yard, an additive halo sprite and a slow flicker; two real point lights put a warm pool on the
  dirt under the near pair. They read at golden hour and they are the only reason shift 11 is
  legible at night.
- **GROUND BOUNCE (6).** A weak warm directional from below (0.46, dropped to 0.10 at night) gives
  every underside a value; the black band across the top of the frame is gone.
- **THE SHADOWS ARE DIRT NOW (7).** Sky bounce 0x7ea6de -> 0x9fb4d2 at 0.78 (was 0.98), ambient
  grey -> warm 0x8a7458 at .44, and the grade's cool split-tone cut from 0.45 to 0.30.
- **THE AIR HAS DUST (8).** 460 motes, three times the size, filling the whole 20 m of air, warm and
  slow-drifting.
- **THE GRADE HAS A SPINE (9).** Contrast 1.19, mid-weighted saturation 1.00+0.34.
- **Verified**: zero console errors across the title, the level board with `#all`, shift 1 intro /
  drop / haul / bay / drive, three autopilot playthroughs, the win panel and night shift 11.

### Still weak (honest, for round 23)
- **THE PALETTE IS STILL WARM-ONLY.** The horizon bands and the floodlights gave the frame a cool
  edge, but the yard itself is still one orange-brown family. Nothing cool-toned lives INSIDE the
  fence: no painted steel, no glass, no water, no cold machine.
- **THE BANDS ARE SMOOTH AND ONLY THREE TONES.** They read as distant hills, not as a scrap-and-slag
  skyline; there is no detail on them (no tip heads, no conveyors, no stacks) and no second-order
  haze layer between the near band and the yard.
- **THE MID-DISTANCE GROUND IS STILL A SHEET.** The two instanced debris fields are sparse enough
  that between 40 and 100 m the floor is one smooth tan plane in most frames.
- **THE MAGNET IS STILL A BRIGHT SILVER BLOB.** Its drum is the most specular surface in the yard and
  it blooms to white at the tight end of the lens; it needs a painted, worn body so the shape of it
  reads instead of the highlight.
- **MATERIALS ARE STILL UNTEXTURED.** No roughness map, no edge wear, no grunge anywhere except the
  floor — every box, drum and beam is a flat MeshStandardMaterial, which is the single biggest
  remaining "prototype" tell.
- **THE DEAD `updateCamera()` BLOCK IS STILL THERE** (~50 lines in the `state!=='play'` branch that
  the render loop never reaches for win/lose). It misled R19 and R20; it should be deleted.
- **Only shift 1 and 11 were looked at this round.** 2-10 and 12-22 remain unverified end-to-end,
  and the bulldozer / shunter / rival beats have never been timed.
- The score is still invented arithmetic and has never been calibrated against a human player.
- Still no touch or gamepad input; still no occlusion fade on the debris fields at the tight lens.
