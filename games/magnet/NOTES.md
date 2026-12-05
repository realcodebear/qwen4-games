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
  bed lamp, lighting re-rig, hand-authored camera rig.
* **R13** — the through road + the SHUNTER train, the GRUBBER rival crew with a race bar, 4 new
  shifts (17-20), 2 new contracts, bay-camera fix.
* **R14** — published shunter timetable + directional audio, a Grubber that fights back and steals
  brass, two new payloads (copper x2 pay, jammer drag), deliveries scaled by load, conditional
  track scenery.

## Round 15 (this round) — FOCUS: FULL PLAYTHROUGH POLISH

### The 10 worst problems I could see when I started this round
1. **The HUD was six unrelated objects** (4 top plates, a contract column, a rail chip, a bottom
   bar, a prompt, a corner legend) — deferred for six rounds. Nothing read as designed.
2. **The crane hid your work.** The bridge girder, the trolley and the cab are all between the lens
   and the hook half the time, so the load and the bed were regularly painted over by structure.
3. **Every shift looked identical** — the same brown golden hour, sky and fog on all 20 shifts.
   NOTES had flagged this as the single biggest remaining variety win since R12.
4. **The scrap was evenly scattered confetti**, not heaps: six clouds of the same six meshes spread
   ±3 m, all at one height, so there was no route to plan and no payload to read.
5. **The heap mounds read as HOLES** — a near-black squashed icosahedron punched into bright dirt.
6. **The shift report was crossed by a bright slab.** Fourteen rounds of screenshots have this; I
   finally traced it: the win camera kept the fogged horizon in frame, so the far ground cut a
   bright diagonal band straight across the payoff shot.
7. **The win/lose shot was framed too wide and too flat** — the loaded bed was a small object in a
   lot of empty dirt, and the truck drove out of it while the bed beacon column stayed behind.
8. **The chain readout collided with the SOUND toggle** in the top-right corner.
9. **The truck meter and the briefing card sat over the drop zone** in the middle-bottom of the
   screen, on top of the bullseye you are aiming at.
10. **Console plates truncated** ("ON THE MA…", "HAZMAT SK…") and doors/panels lay flat on the dirt
    reading as torn sheets of paper.

### Changed
- **ONE CONSOLE.** All gameplay readouts now live in a single 322 px column on the left rail:
  shift + clock on the top row, load / wind / skip on the second, then the truck meter, coil heat,
  CRT integrity, the chain chip and the contract column. The centre of the screen belongs to the
  yard, the bottom belongs to the prompt, and the top-right belongs to the sound toggle only.
  Rows are CSS grid, so nothing truncates at any level.
- **X-RAY CRANE.** `fadeMat` now dissolves any crane fragment within ~1-3.4 m of the line from the
  camera to the hook, on top of the old distance and along-X fades. The girder, walkway, trolley,
  cab, glass, roof, arms and runway legs all use it. The machine you steer no longer hides the
  thing you are steering it onto.
- **EIGHT LOOK PRESETS.** The sky shader now takes zenith / mid / horizon / ground colours, a night
  factor, a moon and a star field from uniforms, and `applyLook()` also drives the sun direction and
  colour, hemi / ambient / fill / rim, fog colour and range, exposure, IBL intensity and bloom.
  `LOOK_MAP` scripts the campaign dawn → morning → high sun → dust haze → overcast → golden hour →
  dusk → NIGHT and back; endless is night. Night is floodlit, not pitch black.
- **AUTHORED HEAPS.** The pool is sorted into families, each family gets its own mound placed at
  least 8.5 m from the others, pieces STACK in layers (up to 4 high) and the specials (brass, coils,
  copper, jammers, bottles, CRTs) are seeded first so they always get a visible heap. Mounds are
  now floor-coloured, low and wide.
- **THE SHIFT REPORT.** The crane, the trolley and the bed's 17 m beacon column are hidden and the
  camera is pitched down onto the bed: no horizon slab, no rust beam, the loaded bed is the subject.
- Panels lean instead of lying flat; HUD labels shortened; objChip reads "0 / 3 in skip".

### Verified
Shot-tested shift 1 (start, brief, drop, carry, full autopilot win), shift 9 (night), shift 18 and
shift 20, a forced win, a forced loss, RETRY, NEXT and the level-select board with `#all`:
**zero console errors** on every run.

## Still weak (honest, for round 16)
- **The gantry can still drive into empty desert.** The clamp allows x to -23 and z to ±15 while the
  heaps live inside the fence; there is no wall, no penalty and no reason to stop. A visible hard
  boundary (bump stops + a shove back) would tighten every shift.
- **The rival chip is cramped** inside the console — "YOU 0 kg GRUBBER 0 kg" runs into one line and
  the race bar is 6 px tall. It deserves its own plate, and the Grubber is still off-camera most of
  the time so the race is read, not seen.
- **No touch / gamepad**, and no ghost of your best run to give a cleared shift a reason to revisit.
- **The scrap palette is still warm-on-warm.** Rust, ochre and brown dominate; the one cool note
  (teal doors) reads as debris. A per-family colour identity (painted red truck parts, galvanised
  grey, brass) would make the heaps readable at a glance, which is the point of authoring them.
- **Copper and jammer numbers are still untested by a human** (x2 on 90 kg, 55 % speed drag).
- **The play camera still shows the girder** as a solid rust beam across the upper frame when the
  hook is under the bridge — the x-ray only clears it within a few metres of the hook.
- **The end shot is now a good picture of an EMPTY bed** when the player quits early or the win was
  forced; a real win fills it, but the confetti is small for the biggest moment in the game.
