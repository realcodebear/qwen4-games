# MAGNET — Scrapyard Magnet Crane

## Pitch
Golden-hour scrapyard, one-button magnet crane. Drive the gantry (WASD), SPACE is the ONLY button:
drop the magnet, it latches onto scrap, the winch hauls automatically, SPACE again releases the load
onto the glowing green truck bed (or the orange hazmat skip). 20 shifts + endless, 1-3 medals by
par time and two bonus contracts per shift.

## Older rounds (summary)
* **R1-R3** — real gantry + one-button loop, bloom/IBL/cab, 12 shifts each adding an idea.
* **R4-R5** — yard tightened, weight ladder, authored contracts, medal rule, chain multiplier,
  held-load tag, off-screen pad arrows, Web Audio music, live contracts.
* **R6-R7** — camera framing fixes, 3rd-star bug, art direction pass (palette, HUD plates).
* **R8** — coil heat mechanic, 4 late shifts, magnet skins, contact shadows / oil decals / ruts.
* **R9** — precision bullseye drops, auto-framing camera, curve rebuilt, medal rating, HUD declutter.
* **R10-R11** — the bed fills with real scrap clones, tight camera on the load, slow-mo + hit-stop.
* **R12** — art direction: bed lamp, lighting re-rig, scrap palette lifted, hand-authored camera rig.
* **R13** — NEW CONTENT: the through road + the SHUNTER train, the GRUBBER rival crew with a race
  bar, 4 new shifts (17-20), 2 new contracts, bay-camera fix, girder fade doubled.

## Round 14 (this round) — FOCUS: FUN AND DEPTH

### The 10 worst problems I could see when I started this round
1. **The shunter was a coin flip.** Random 15-25 s cycle, random direction, no way to plan — pure
   punishment with a 2.6 s "oh no" banner. Nothing to learn, nothing to master.
2. **The horn came from nowhere.** A mono `sndHorn()` regardless of which way the consist came from,
   so the most important audio cue in the game told you nothing.
3. **The Grubber was a metronome.** Fixed 140-270 kg per load, fixed idle timer, never reacted to
   your score, never stole anything, hopper never filled. It could not beat you, so it was not an
   opponent — it was a progress bar.
4. **Two new payload ideas were missing entirely.** 20 shifts hauled the same 9 meshes; every new
   shift added a hazard to dodge but never a decision to make.
5. **Every delivery hit the same.** A 30 kg can and a 520 kg coil produced the same burst, the same
   shake, the same 0.05 s hit-stop and the same thud. The biggest moments felt like the smallest.
6. **The through road was in the yard on all 20 shifts**, including the 16 with no train — a rule
   with no rule attached, cutting the working area in half.
7. **Contract labels were still truncated** ("OUT-HAUL THE GRU…", "NEVER CAUGHT BY THE SHU…") and
   the rail/rival chips butted their labels together.
8. **The shift report never mentioned the race** or made the record feel like a thing to chase —
   "NEW BEST" was a grey word at the end of a line.
9. **The new timetable had no home in the HUD** the first time I tried it — the chip wrapped onto
   three lines over the yard.
10. **No reason to replay a cleared shift**: nothing new to find, no payload gamble, no score to
    beat against an opponent.

### Changed
- **THE SHUNTER IS NOW ON A PUBLISHED TIMETABLE.** Fixed cycle per shift (`L.cycle`, 15 s early →
  12 s on Deadlock), direction **alternates in order**, first pass deliberately late so you can read
  the chip before it matters. New always-on **timetable chip** under the clock: countdown, direction
  arrow, a fill bar and a green "safe window" band on the last seconds. Crossing text switches
  TRACK CLEAR → CROSSING CLOSED IN n → SHUNTER PASSING.
- **CROSSING CLEARED pays.** Being off the lane for a whole pass gives **+1.5 s**, a green ring, a
  chain sting and ticks the new **CLEAR THE LINE 5 TIMES** contract — so waiting for a train is now
  a decision with a reward, not dead time.
- **Directional audio.** New `panHorn()`/`panOf()` pan the horn, the approach rumble and the pass by
  the camera's right vector, so you can hear which way the lane is being swept.
- **THE GRUBBER FIGHTS BACK.** Catch-up `rage` (faster trolley, shorter pauses, bigger loads when
  you are 400+ kg ahead, eases off when it leads), it now **steals PRIZE brass** on the shifts with
  `rivalSteal` (pink burst, "-YOUR BRASS" callout, sad sting), its **hopper visibly fills**, and it
  **taunts** on every lead change ("GRUBBER PULLS AHEAD!" / "WE ARE AHEAD — HOLD THE LINE").
- **TWO NEW PAYLOADS.** `copper` — a strapped bundle of copper pipe, 90 kg, **pays x2** with a
  confetti + x2 callout, and the **HAUL THREE COPPER BUNDLES** contract. `jam` — a dead
  electromagnet, 210 kg, **drags the gantry to 55% speed and whips the cable** with arcs and a buzz.
  Both are seeded into shifts 10, 13-20 and endless, so the back half of the campaign is now about
  *what to carry*, not only what to dodge. Both have their own prompt lines and briefing text.
- **Deliveries are scaled by load.** `q = kg/520` drives the burst count, deck-dust shockwave,
  spark sprays, a second ring wave, a deeper shake, a longer hit-stop and a rising chain sting; big
  loads now feel like superloads.
- **Track scenery is conditional** — rails, sleepers, ballast and both crossing signals are hidden
  on every shift without a train.
- **HUD**: contracts column widened to 304 px (no more ellipsis), the shunter contract renamed
  "NEVER HIT BY THE SHUNTER", the timetable chip given a proper flex header, and the shift report
  now ends with the **race result** ("BEAT THE GRUBBER 17800 vs 9400 kg").

### Verified
Shot-tested levels 1, 17, 18, 19 and 20 plus a forced win and a forced loss: **zero console errors**,
timetable chip readable, copper + jammer spawning, rival race bar and hopper fill live, win/lose
panels intact.

## Still weak (honest, for round 15)
- **The yard still looks the same on every shift.** Same dirt, same sky, same ridge, same lighting.
  A per-shift time-of-day / weather preset (dawn → dusk → night, dust haze, rain on the coil shifts)
  is the single biggest remaining variety win and nobody has done it.
- **The scrap heap is still visual noise**: flat-topped mounds of 9 meshes, and axles/brass dominate
  the colour. Piles need authored shapes (a crushed-car stack, a tyre wall, a drum rack) and a
  weight-graded colour mix so the player can plan a route by looking at the yard.
- **The HUD is still 6 separate objects** (4 top plates, a contract column, a rail chip, a bottom
  bar + prompt + legend). One clustered console would read as designed; this keeps getting deferred.
- **The Grubber's taunts are world text only** — no voice, no character, and it is off-camera most
  of the time, so the race is still read through a bar rather than seen.
- **Copper and jammer are untested by a human.** Their numbers (x2 on 90 kg = 180 kg for a light
  piece; 55% speed drag) are guesses. The `line` contract may be too easy on a 15 s cycle.
- **No touch / gamepad**, and no ghost/best-run replay to give a cleared shift a reason to revisit.
- **The lose shot is dull** — the beauty push-in plays over an empty bed in the dark.
