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
* **R18** — THE GANTRY MOVED AGAIN (the working-limit `else` had bound to the wrong branch since
  R16); the FLATBED mobile bay (x1.6 pay) + shifts 21-22; the floor back to dirt; `window.DBG`.
* **R19** — THE SHOT SOLVED: a measured FIT + RECENTRE rig, the crane un-ghosted, a REAL SCORE with
  an operator rating and saved records, the medal ladder re-measured, pop-up lanes + hard outlines.
* **R20** — the lens backed off and unpinned (1.62 x 1.42 slice, 17-27 m), a `camWide` idle wide
  shot, fog pulled to 62 m, two instanced debris fields + containers outside the fence, the load tag
  clamped. Claimed camD 17-20 m.

## Round 21 (this round) — FOCUS: BUGS, CONTROLS, CAMERA, GAME FEEL

### The 10 worst problems I saw (from 20+ screenshots: title, board, intro, drop, haul, bay,
### drive, pause, win, fail, endless, shift 13, plus two full autopilot playthroughs)
1. **THE WIN/LOSE CAMERA WAS DEAD CODE FOR FOUR ROUNDS.** The "payoff shot" R19 and R20 both
   rewrote lives in `updateCamera()`, whose `if(state!=='play')` branch the render loop NEVER
   reaches — the loop returns early into its own `state==='win'` block. So every note about the
   report camera was about a function that does not run. What actually ran was a 45-degree crane
   down from 16.6 m looking at the bare deck: the shift ended on a bird's-eye of an empty wooden
   floor with the panel parked on it. The reward was never on screen once in twenty-two shifts.
2. **camDist was pinned on 17.0 in every frame of every shift** (R20 measured "17-20"; it was
   17.0, always). The FIT solve wanted closer than its own 17 m floor because a 3 m magnet at 17 m
   only occupies 0.21 of a 2.0-wide NDC frame, so the `clamp(...,17,27)` ate the whole answer.
   The lens never changed: no push-in on a load, no pull-back at speed, no drama, ever.
3. **THE SHIFT OPENED WITH A HARD CUT.** One frame of title yard, next frame of the working shot.
4. **THE TRUCK WAS ON FIRE.** Chrome at roughness .18 / env 1.8 caught the sky and the key light
   and bloomed into a white-orange fireball parked on the cab — the goal object looked like a
   burning box in every single frame. The magnet's mirror-polished contact face did the same to
   the hero object.
5. **THE CABLE WAS A 1-px HAIRLINE.** .07 radius, dark texture: during a haul the machine was a
   floating disc with no visible link to anything.
6. **THE CARRIED LOAD HAD NO WEIGHT.** Every scrap prototype was cloned at a uniform 1.45 scale,
   so a 30 kg CRT and a 520 kg coil looked identical in the heap, on the magnet and in the bed.
7. **THE RIDGE RING READ AS TORN BLACK PAPER.** Flat-shaded icosahedra at 215-300 m with `fog:false`
   put huge near-black wedges across the top of every frame — the ugliest thing in the game.
8. **THE BRIEFING CARD BLOCKED THE DROP RETICLE FOR 2.6 s** — long enough to drive the first two
   loads blind, and it never responded to the player.
9. **THE TRUCK WAS A RED LUNCHBOX** — one rounded box, no silhouette (open since R20).
10. **THE PAYOFF/LOSE PANEL SAT ON A FLAT BROWN PLANE** with no sky, no horizon and no subject.

### Changed
- **THE REAL PAYOFF SHOT (1,10).** Rewritten where it actually executes: a lens just above the deck
  line (y 6.6, r ~19 m) that looks slightly down across the pile, rides out with the truck as it
  pulls away, and puts the loaded bed on the left third with the horizon and sunset behind it. The
  dead branch in `updateCamera()` is still there but is now marked as dead in a comment.
- **THE LENS IS AUTHORED, NOT SOLVED (2).** Distance now comes from the job — 18.8 m surveying an
  empty hook, 15.4 m on a load, +4.4 when the yard is being read, +0.55 per m/s over 3.5 for speed,
  clamped 14-30 — and the fit loop keeps only its RECENTRE and a one-way push-out safety. Measured
  over two autopilot shifts camD now rides **14.8-23.2** instead of a constant 17.0.
- **THE SHIFT OPENS ON A MOVE (3).** `camIntro` flies the lens in from the title pose over 1.15 s
  (smoothstep) on every start, so the player is handed the machine instead of dropped into it.
- **THE FLARES ARE OUT (4).** Chrome is brushed stainless (roughness .38, env .85), headlights are
  dim, and the magnet's contact face is no longer a sky mirror (roughness .36, env .95).
- **THE MACHINE READS (5).** The rope is .115 radius with an emissive warm core — the gantry,
  trolley and hook are one connected object again while the cable runs.
- **THE WEIGHT LADDER IS VISIBLE (6).** Scrap is scaled .78-1.63 by kg in the heap; the held load
  bulks up a further 30% while it hangs and settles back when the magnet lets go, so a coil reads
  as a monster on the cable and a TV as the trinket it is. The delivered bed pile follows the same
  scale, which is why the 3-star run now ends on a heap of drums of different sizes.
- **THE HORIZON IS A HAZE BAND (7).** Ridge rings are smooth-shaded, subdivided and a stop lighter
  (0x544a5e / 0x635869) so they sit behind the sky instead of punching holes in it.
- **THE BRIEFING CARD GETS OUT OF THE WAY (8).** Any key press cuts it to 0.45 s.
- **THE TRUCK HAS A SILHOUETTE (9).** Swept roof deflector, sleeper bulge, mud flaps, side pods.
- **Verified**: zero console errors across title, level board with `#all`, shift 1 intro/drop/haul/
  bay/drive/pause, two full autopilot wins (1526 kg and 1562 kg, 3 stars, 34-46 s in hand), a
  forced fail, endless night, and shift 13 (wind + coil heat + rival live).

### Still weak (honest, for round 22)
- **THE RIDGE RINGS ARE NOW SMOOTH PURPLE POTATOES.** The shards are gone but at 200-300 m with no
  fog they are big soft violet blobs; the far ground under them is still a flat brown plane.
- **THE MACHINERY STILL DROPS OUT OF FRAME WHILE HAULING.** The distance now breathes, but the fit
  group is still only the hook + load — the trolley and bridge are context, never framed.
- **`updateCamera()`'s whole `state!=='play'` block is dead code** (~50 lines) and will mislead the
  next reader exactly as it misled R19 and R20. It should be deleted, not documented.
- **The score is still invented arithmetic** (10 pts/kg, x260/s, grade cuts at 14/20/26). A 3-star
  bot run scores 38.5k on shift 1; nothing has ever been calibrated against a human.
- **Only shifts 1 and 13 were looked at this round.** 2-12, 14-22 are unverified end-to-end and the
  bulldozer / shunter / rival beats have never been timed.
- **The camera can still put foreground scrap between the lens and the hook** at the tight end of
  the new range (camD 14.8 puts the lens near the heap rim); no occlusion fade on the debris fields.
- Everything older that no round has touched: the golden-hour look is still warm-dominant, the spoil
  heaps are still smooth dunes, and there is still no touch or gamepad input.
