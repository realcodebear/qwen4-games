# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (or the orange hazmat skip). 20 shifts + endless, 1-3 medals by
par time and two bonus contracts per shift.

## Older rounds (summary)
* **R1-R5** — real gantry + one-button loop, bloom/IBL/cab, 12 shifts each adding an idea; yard
  tightened, weight ladder, authored contracts, medal rule, chain multiplier, held-load tag,
  off-screen pad arrows, Web Audio music, live contracts.
* **R6-R9** — camera framing fixes, art direction pass, coil heat + magnet skins + contact shadows,
  precision bullseye drops, auto-framing camera, curve rebuilt, HUD declutter.
* **R10-R12** — the bed fills with real scrap clones, tight camera on the load, slow-mo + hit-stop,
  bed lamp, lighting re-rig, hand-authored camera rig, filmic shoulder in the grade.
* **R13** — the through road + the SHUNTER train, the GRUBBER rival crew with a race bar, 4 new
  shifts (17-20), 2 new contracts, bay-camera fix.
* **R14** — published shunter timetable + directional audio, a Grubber that fights back and steals
  brass, two new payloads (copper x2 pay, jammer drag), deliveries scaled by load.
* **R15** — ONE left-rail console instead of six floating plates; X-RAY crane; EIGHT look presets
  (dawn → night) driven by `applyLook()`; authored scrap heaps that stack in layers; the shift
  report camera re-aimed at the bed; panels lean instead of lying flat.

## Round 16 (this round) — FOCUS: BUGS, CONTROLS, CAMERA, GAME FEEL

### The 10 worst problems I could see when I started this round
1. **ONE ORANGE SOUP.** Ground, scrap, fog, sun and grade all shared one hue. The whole frame was a
   single rust colour at a single value — you could not tell scrap from dirt, and the yard had no
   depth. This has been the top complaint since R12 and R15 only fixed the *look presets*.
2. **A row of bright ORANGE PYRAMIDS along the horizon.** Traced it: the distant ridge ring sits at
   215-300 m, past `fog.near` 135, so it was 40-80 % dissolved into the bright warm fog and
   rendered as huge tan wedges filling the top quarter of every frame. The single most
   placeholder-looking thing in the game.
3. **THE CRANE PAINTED OVER THE WORK.** The x-ray only cleared steel within a couple of metres of
   the camera→hook ray, but the bridge girder sits at exactly the trolley's X, so
   `abs(x - girderFocus)` was always ~0 and the girder was **always fully opaque** — a solid rust
   beam across the upper third of every single frame, in all fifteen previous rounds.
4. **The camera was 21 m out.** Magnet + load + tag were under a tenth of the frame; the horizon and
   the ridge ring ate the top 40 %. The hook was not the subject of its own game.
5. **No working limit.** The physics clamp is x [-23, 14.3], z ±15, the heaps live in x [-21, 11],
   z ±12.5 — so whole shifts were spent parked on featureless desert with no wall, no paint and no
   reason to stop. Flagged as the #1 remaining weakness in R15 and not fixed.
6. **The control legend was unreadable.** 10 px `#a8845e` straight onto the dirt — invisible on
   every look including the night crew, i.e. the "how to play" during play was decorative.
7. **The title screen was a smear.** The menu camera was a full 29 m ORBIT centred on the yard, so
   twice a cycle it drove straight *through* the gantry runway legs. Behind it: a dark, low,
   unreadable brown blur under a heavy scrim.
8. **The shift report still had a bright slab across the top** (rounds 1-15) and the confetti was
   tiny for the biggest moment in the game.
9. **The floor was television static.** 11 500 one-pixel speckles on a 30x repeat = sub-2-pixel
   chips shimmering over the entire yard at play distance.
10. **The oil-stain decals read as black HOLES** punched in the dirt — the exact bug R15 fixed for
    the heap mounds, still live on the floor.

### Changed
- **COOL FLOOR / WARM SCRAP.** The dirt is now a cool, mid-value slag grey (base `#7d8286`, material
  `0xb6bbbf`) instead of warm iron-ore dust, the grit is a fifth as many chips and three times
  bigger, the repeat is 13x not 30x, and the oil stains are 30 % opacity. The scrap palette
  (galvanised grey, teal doors, sage fridge, brass axle, rust drums) now sits *against* the floor
  instead of inside it. The grade's shadow cool is dialled from `.86/.97/1.16 @ .52` to
  `.93/.985/1.09 @ .34` and the desaturating S-curve from `.13` to `.05`, saturation `1.16 → 1.30`
  — the previous push had turned the dark floor VIOLET.
- **HORIZON FIXED.** The distant ridge ring opted out of fog and is authored dark
  (`0x241f2c` / `0x2c2734`, heights cut ~40 %), and the near scrap mountains went from `0x4c3b30`
  to `0x2f2a28`. The horizon is now a flat dark silhouette band under the sky — depth, not objects.
- **GHOST CRANE.** New `uGhost` uniform in `fadeMat`: the whole machine is 34 % opaque while you
  play and 100 % on the menu and in the report. The girder, cab, trolley, glass, walkway and legs
  can no longer hide the thing you are steering them onto.
- **CAMERA A THIRD CLOSER.** `CAM_D_EMPTY 21 → 15.4`, `CAM_D_LOAD 19 → 14.2`, bay pull `4.5 → 3.0`,
  pad pull `.34 → .38`. The hook is now the subject and the yard still reads around it.
- **THE WORKING LIMIT IS REAL.** A painted hazard border on the ground exactly on the clamp
  rectangle, a ring of low dark buffer posts with red caps at 5 m spacing, hazard buffer beams on
  the two X ends, and hitting one is an EVENT: the gantry rebounds (`vx *= -.18`), sparks burst off
  the buffer, the camera shakes and the hanging load gets a shove. You can now feel the yard.
- **LEGEND IS A PLATE.** 11.5 px `#f0d3a8` on a dark bordered plate with an amber edge, keycaps in
  `<b>`. Readable on every look.
- **TITLE SCREEN.** The orbit is a fixed three-quarter from the south-west that only drifts
  (no more flying through the runway legs), higher and further back so the whole yard, the truck and
  the sun are in one composition, and the scrim is lighter (`(.30,.62) → (.20,.50)`).
- **THE SHIFT REPORT IS A REAL PICTURE.** The end camera is a 45-degree crane-down
  (`y 12.4 → 16.6`, target `y 1.1 → 0.5`), so the horizon is a quarter above the top edge: the
  bright slab that has been in every screenshot since round one is gone and the loaded bed is the
  subject, with the confetti over it.

### Verified
`node shot.mjs` with 20+ screenshots: menu, level select with `#all`, shift 1 start → brief → drop →
carry → bullseye → report, the far corner (limit bump), shift 9 (night), shift 20, endless, a forced
win and a forced loss. **Zero console errors on every run.**

## Still weak (honest, for round 17)
- **The ghost crane over-ghosts at the delivery bay.** At 34 % the girder is nearly invisible, which
  is right over the load, but on shifts with the sun behind it the ghost girder becomes a pale glass
  slab across the truck. It wants a *depth-aware* ghost (fade only what is nearer than the hook) or
  a per-part value: girder 0.25, trolley/cab 0.55.
- **The briefing card still sits bottom-centre over the drop zone** for its first ~3 s, exactly on
  the bullseye you are aiming at. It should slide out of the way or move to the top rail.
- **The floor is still too pale in the sunlit half** — the grade's warm-highlight lift plus the new
  cool albedo makes the far dirt go pinkish-white while the near dirt stays grey. One value curve,
  two looks; it wants the ground albedo driven by `applyLook()`.
- **The scrap palette is still warm-dominant.** The floor fix helped enormously but the heaps are
  still mostly rust + ochre; a per-family colour identity (painted red truck parts, galvanised grey,
  brass) is still the next readability win.
- **The Grubber is still off-camera most of the time**, so the race is read from the bar, not seen.
  The rival chip is still cramped inside the console.
- **No touch / gamepad**, and no ghost of your best run to give a cleared shift a reason to revisit.
- **Copper (x2 on 90 kg) and jammer (55 % drag) numbers are still untested by a human.**
- **The gantry rebound at the limit can stall you**: `vx *= -.18` plus the 0.35 s cooldown means
  holding a direction against a wall now buzzes. It should coast, not bounce, when you keep pushing.
