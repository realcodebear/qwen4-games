# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks and the SPINNING WINDMILL, jump the gun-car
burst, punch or stomp bandits, SWAT HAWKS out of the air, BOLT loose longhorns over the
side, STOMP the ironclads, hunt the WANTED riders, DRAFT a boon at every stage break,
spend ADRENALINE, hit the loot quota, beat the three score gates, reach the green gate.
5 hearts on the opening runs (3 later), 3 stars, a rank letter, a time medal, a live PB,
best score in localStorage, 5 rider outfits, 24 runs + endless LONG HAUL, level select,
`#all` / `#lvlN` / `#win` / `#lose` / `#lvlN+kind` / `#adr` / `#draft` / `#dump`,
`window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, `mills`, `air`, an optional `slick`, `ground`, `lip`
(`groundAt(z,x)`) and `pal`. Pooled Points particles + rings, pooled bullets/bombs,
Web Audio sfx + wind bed + clacks + music, chase camera, composer, `PALS[]`.
World Z0=-300..Z1=3050. `DBG.auto(on,lvl)` is a bot player; shot.mjs `auto:<ms>,<lvl>,<every>`.
`rockTri(mat,tile,strata)` patches any MeshStandardMaterial with a world-space triplanar
noise + strata + distance-detail pass. Screen-left is +x, i.e. the SHADED wall.

## OLD ROUNDS (compressed)
- R1-R9: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, sharpshooter,
  endless LONG HAUL; hurdle/stack/vent, NEAR MISS + bullet-time; legibility, slide, WALLX 31,
  level select; TORN DECK, SWINGING WRECK, BULL, THROWER, WAVES, results crane; WARM-UP ZONE,
  four STAGES per run, RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, wall UV retile, cliff vertex colours; SHADOWS FIXED, plank
  deck, PMREM env, motes + light shafts, brass HUD.
- R13-R16: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, runs 17-19, medal scorecard; WANTED
  RIDERS, outfit unlocks, time medals, named combo tiers; gorge layer, `DBG.auto` bot, real
  fps counter; gamepad + touch input, run rail with stage ticks, single banner queue.
- R17-R21: ART/LIGHTING PASS (metric rock tiles, sun-dominant, dust fog, speed lines); THE
  CATTLE CAR + THE IRONCLAD, runs 20-21; camera push-back, crimson cape, loot outline; run
  rail rebuilt as brass instrumentation, banner ribbon, crate bands; K.O. payout bug, camera
  deck-centred, mercy zone, HUD chips cut to 8, pause/results scrims.
- R22-R24: ART PASS (world-space triplanar `rockTri`, palette re-order, terraces pushed
  down/out); THE DRAFT, THE CANYON HAWK, THE WINDMILL CAR, runs 22-24; THE RIDER REBUILT
  FROM ZERO + difficulty curve rebuilt (bot finally FINISHED RUN 1), draft clock, live PB.
- R25: LIGHTING + GRADE PASS (totals down ~35 %, shaded wall lifted, no black MIX); the rider
  got a third value and dark leather arms; the dust chase became a real clock; strata down,
  ochre dust; 119 dead lines deleted.

## ROUND 26 — THE GAME FINALLY LOOKS AND PLAYS LIKE A RUNNER

### The 10 worst problems (shot.mjs, 20 screens, harsh review)
1. **THE RIDER WAS A TICK.** Rounds 19 and 21 each pushed the rig further back to "read the
   deck"; by R25 he was 150 px tall in a 720 px frame at the bottom of a canyon. He read as
   scenery, not as the thing you control.
2. **THE RIDER SWAM OUT OF FRAME.** Lens tracked x at 0.45 and the aim at 0.62, so a strafe
   to the edge of the 4.7 m lane parked him a third of the way off the picture.
3. **THE FOV WAS PUMPED BY THE SCREEN SHAKE.** `+sh*4` degrees on every impact made the whole
   gorge lurch in and out and the rider grow and shrink on every hit — the jankiest thing
   in the frame.
4. **THE DUST CHASE COULD NEVER REACH YOU.** The R25 economy pinned the gap at 34-42 m while
   the danger ramp only started at 13 m. The veil, the dustbar, the thump, the shake, the
   chip and the "CAUGHT BY THE DUST" loss were all unreachable code. The run's only clock
   was invisible and effectively absent.
5. **NOTHING TOLD THE PLAYER THE WALL EXISTED.** No gauge, no number, no warning until the
   last 4 metres.
6. **ADRENALINE PAID A NUMBER AND NOTHING VISIBLE.** It filled to 1.00 in six seconds, sat
   there, and the burst was double score + smash — no answer to the one threat in the game.
7. **THE CLIFFS WERE SMOOTH AT 20-60 m.** The 4 m triplanar tile was the only detail, so a
   third of every screenshot was a flat cream gradient.
8. **EVERY BANDIT CARRIED A WHITE BOX.** A 0.56x0.46x0.52 box pushed 7 cm through a 0.44 m
   deep torso cylinder — a flat cream slab on the back, a rendering-bug read at 15-30 m.
9. **THE SHADED WALL WAS NAVY.** The bounce light was 0x9fc4ff at 0.95, a saturated
   cornflower that painted a blue-purple band across the left cliff.
10. **THE SCORE CONSOLE WAS AN EMPTY BOX.** Stars, a goal line and a pace pill, and none of
    the run-critical danger in it.

### What I changed
1. **CAMERA REFRAME (the big one).** back 6.75->5.25, ty 3.58->3.02, aim y 1.90->1.66,
   look-ahead 23->19.5 m, crane lift 2.5->0.9x. He is roughly twice the size on screen and
   30 m of deck is still readable.
2. **LATERAL LOCK.** cam x 0.45->0.60 and camLook x 0.62->0.82: he now stays inside the
   middle third at every x while the lens still trails him.
3. **FOV CLAMPED to 58-74 and the shake term removed.** Sprint is a push, not a fisheye;
   impacts no longer resize the world.
4. **THE DUST ECONOMY REBUILT.** Ceiling 42->34 m, chase speed 1.055->1.032, drain x0.55->0.62,
   start gap 38->30, and the danger ramp moved from 13 m to **22 m down to 4 m**. Cruise
   bleeds, sprint recovers, braking is punished, and the red zone is the last third of the
   gauge. The bot still FINISHES RUN 1 (33 s, 3 stars, GOLD) — verified.
5. **THE DUST GAUGE.** A live `DUST ▬▬ 27 m` readout in the score console that fills as the
   wall comes up and goes hot inside the ramp, plus a once-per-run banner
   "THE DUST IS CLOSING — HOLD W, SPRINT IT OFF", and the veil pushed from 0.66 to 0.80.
6. **ADRENALINE NOW OUTRUNS THE DUST.** The burst throws the wall 11 m back and wipes the
   danger ramp, so the meter is the escape button and the gauge visibly jumps.
7. **ROCK DETAIL AT DISTANCE.** Two extra octaves (2.6x and 6.1x) of the same tile, faded in
   8->24 m and held to 80 m where the fog takes over. Near rock keeps its soft grain, far
   rock grows pitting.
8. **THE BANDIT'S BACK IS A SHIRT NOW** — an open-ended cylinder a hair larger than the
   torso instead of a box through it.
9. **THE BOUNCE LIGHT IS A DESATURATED SKY GREY** (0xc6ccd2 @ 0.92): cool shadow, no navy.

### Verified with shot.mjs (zero console errors on every shot)
Menu; RIDE; D/A/SHIFT/SPACE/F/C/S in action; the adrenaline burst; the dust warning and the
hot gauge; a full bot run of RUN 1 to the gate (33 s, 3 stars, GOLD TIME, 60 fps); `#win`;
`#lose`; `#draft`.

### Still weak — round 27 starts here (honest)
- **A LOOT BAG'S HALO STILL BLOOMS A GOLD RING ONTO THE RIDER'S HAT.** The `near` gate is
  13 m from the LENS, but with the R26 camera the rider is only 5.25 m off it, so a bag
  15 m ahead overlaps his head. The gate has to be measured from the RIDER, not the lens.
- **THE FRAME IS STILL ONE FAMILY.** Deck, cliffs and rider are all warm tan; the only cool
  thing left is the sky. The palettes need a real complementary accent (a cold shadow
  value on the deck, a saturated prop colour) or every run will keep reading as sepia.
- **THE NEAR BUTTRESS SLABS ARE STILL FLAT QUADS** in the bottom corners of the frame,
  especially bottom-right. They need vertex relief or a darker contact value.
- **THE CAMERA MAY NOW BE A TOUCH TOO LOW.** At ty 3.02 the bottom eighth of the frame is
  empty deck and huge near crates get cut. Try 3.2-3.3.
- **THE HAWK AND THE WINDMILL HAVE STILL NEVER BEEN SEEN ON CAMERA.** `#lvl23+wind` keeps
  landing on an empty deck. Needs a `DBG.mk` that freezes the rider and lights the car.
- **LEVEL LENGTHS ARE STILL NOT MONOTONIC** (run 19 is 2900 m, run 20 is 2100 m).
- **ADRENALINE STILL FILLS IN ~6 s** and the bot never spends it; the gain rates have never
  been tuned, only the payout.
- **NO UNLOCK IS TIED TO THE HEART TANK**, and the 5-heart opening runs may still be too
  easy now that the dust clock actually runs.
- **THE END PANEL'S "<1s RUN"** only shows via the `#win`/`#lose` debug routes, but the
  gate row still prints "814 / 820 m" with a tick on a win.
