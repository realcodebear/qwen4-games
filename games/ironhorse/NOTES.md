# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks and the SPINNING WINDMILL, jump the gun-car
burst, punch or stomp bandits, SWAT HAWKS out of the air, BOLT loose longhorns over the
side, STOMP the ironclads, hunt the WANTED riders, DRAFT a boon at every stage break,
spend ADRENALINE, hit the loot quota, beat the three score gates, reach the green gate.
3-5 hearts, 3 stars, a rank letter, a time medal, best score in localStorage, 5 rider
outfits, 24 runs + endless LONG HAUL, level select, `#all` / `#lvlN` / `#win` / `#lose` /
`#lvlN+kind` / `#adr` / `#draft` / `#dump`, `window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, `crit` (steers), **`mills` (rotors)**, **`air` (hawks)**,
an optional `slick`, `ground`, `lip` (`groundAt(z,x)`) and `pal`. Pooled Points particles +
rings, pooled bullets/bombs/grenades, Web Audio sfx + wind bed + clacks + music, chase
camera, composer, `PALS[]`. World Z0=-300..Z1=3050. `DBG.auto(on,lvl)` is a bot player;
shot.mjs `auto:<ms>,<lvl>,<every>`. `rockTri(mat,tile,strata)` patches any
MeshStandardMaterial with a world-space triplanar noise + strata pass.

## OLD ROUNDS (compressed)
- R1-R5: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, SHARPESHOOTER,
  endless LONG HAUL; HURDLE/STACK/VENT, NEAR MISS + bullet-time, live star gates.
- R6-R9: legibility, dust-chase sign, slide, camera rig; WALLX 31, level select; TORN DECK,
  SWINGING WRECK, BULL, THROWER, WAVES, results crane; WARM-UP ZONE, four STAGES per run,
  RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, wall UV retile, cliff vertex colours; SHADOWS FIXED, plank
  deck, PMREM env, motes + light shafts, brass HUD.
- R13: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, runs 17-19, medal scorecard.
- R14: WANTED RIDERS (bounty board), outfit unlocks, time medals, named combo tiers.
- R15: gorge mid-distance layer, `DBG.auto` bot, real fps counter, distance-spaced bounty riders.
- R16: gamepad + touch input, run rail with stage ticks, single banner queue.
- R17: ART/LIGHTING PASS — metric rock tiles, sun-dominant lighting, dust fog, speed lines.
- R18: THE CATTLE CAR (BOLT / BULL-DOGGE), THE IRONCLAD (punch rings off), runs 20-21.
- R19: camera push-back for 45 m of readable deck; car ENDS legible; crimson cape; loot outline.
- R20: run rail rebuilt as brass instrumentation; banner ribbon; level select scrolls; results
  panel scrim; crate bands; abutments pushed back.
- R21: K.O. payout bug fixed; camera deck-centred; mercy zone tuned; HUD chips cut to 8;
  feed repeat merging; pause/results scrims; scree ribbon rebuilt.
- R22: ART PASS — world-space triplanar rock shader (`rockTri`), palette re-order (jade /
  teal / amber beats in the first act), near terraces pushed down and out, shaded cliff
  bounce lifted, rock bridges de-plasticised, periodic sky ridge (no seam), bumpScale 0.7.

## ROUND 23 — NEW CONTENT: THE DRAFT, THE HAWK, THE WINDMILL, THREE NEW RUNS

### What I added (the brief for this round was NEW CONTENT)
1. **THE DRAFT — a boon drafted at every STAGE BREAK.** The biggest system change. When a
   stage fires the world drops to **5 % speed** and three cards deal: PATCH YOU UP (+1 heart,
   and the tank then holds FIVE), DEEP POCKETS (+2 dyno), MARKED BAGS (loot pays ×2 to the
   gate), LODDEN HAND (loot is dragged to your hand), STEEL PLATE (eats the next hit that
   would cost a heart), IRON LUNGS (adrenaline fills 60 % faster and burns 6.4 s instead of
   3.4 s), LONG STRIDE (+9 % pace, higher jump), THE LINE PAYS (+1500). Keys 1/2/3, A/D +
   SPACE, or click; the world auto-picks after 7 s so you cannot stall; the run resumes with
   the stage wave firing behind the pick. A DRAFT chip in the HUD lists what you bought.
   `S.boon{loot2,mag,shield,adr,swift}` and `S.maxH` are reset in `startLevel`. This is the
   first system in twenty-two rounds that lets a run be BUILT rather than handed to you.
2. **THE CANYON HAWK — the first foe that attacks from the air.** Every previous enemy stood
   on the deck. The hawk rides the slipstream at 3.5 m, picks the lane you are in, paints a
   **pulsing red target ring on the planks for 0.55 s**, then dives. It cannot be blocked,
   slid under or run around — you move sideways, or you **punch it out of the sky (+320,
   better than anything standing on the planks)**. Body, head, beak, tail, two flapping
   wings, a BackSide outline shell so it reads against a sunlit sky, a soft deck shadow that
   scales with altitude, a spark trail on the dive and a dust puff on the pull-out.
3. **THE WINDMILL CAR — the first obstacle that turns about a vertical axis.** Three iron
   paddles (2.1 m tall, radius = the lane) sweep the deck on a mast with a gear head. The
   mast is jumpable; the paddles are NOT — you can only cross on the **gap between blades**.
   Collision is polar: the rider is transformed into the rotor's frame and each blade is
   tested by radial reach and perpendicular offset. Adrenaline SHOTS the mill apart (+260).
   Warned by hazard chevrons 2.6 m ahead and a painted turntable ring on the planks.
4. **THREE NEW RUNS (22-24), campaign now 24 runs + endless:**
   · 22 **Hawk Hollow** (1 900 m, dawn-jade) — introduces hawks, 30 % of wagons, cattle + trestle.
   · 23 **The Mill Line** (2 150 m, jade dusk) — introduces windmills, 3 of every 11 wagons.
   · 24 **The Long Draft** (2 600 m, ember night) — everything at once, hawks + mills + guns
     + rotten decks, and it is sold as the draft run.
   Endless took `wind` in its mix and a 16 % hawk chance.
5. Menu now says **24 runs** and lists the DRAFT and the hawks/windmills in HOW A RUN GOES.

### Verified with shot.mjs (zero console errors on every single shot)
Menu; run 1 with W/A/D; the draft overlay (`#draft`) and a real pick (`Digit1` → the
"DRAFTED · 1/4 IRON LUNGS" banner plus the DRAFT LUNGS chip); three bot runs of level 23 at
56-61 fps; levels 22, 23 and 24 loaded and played; the lose panel; `#dump` shows `w` cars in
the consist and the bot taking "PADDLED!" from a rotor.

### Still weak — round 24 starts here (honest)
- **THE WINDMILL'S ON-SCREEN READ IS UNVERIFIED.** The collider is proved (the bot got
  PADDLED!) and the consist dump proves `w` cars stream, but in eleven attempts at
  screenshotting one I never caught it in frame — the streamer is random and every run died
  or drafted first. **NEXT ROUND: make `#lvlN+wind` freeze the rider 12 m out and LOOK at it,
  then judge the silhouette.** Do not trust that it reads.
- **THE BOT STILL DOES NOT FINISH A RUN.** It died at 282 m on level 23 (three hearts gone:
  a crate at 105 m, a paddle at 131 m, something at 226 m). Nobody has watched a full consist
  end to end in twenty-three rounds. The draft now also interrupts the bot, so the failure
  modes are less observable than they were.
- **THE HAWK IS UNSEEN IN A CLEAN SHOT.** It exists (a dark shape over the deck in one shot)
  but I have never captured it mid-dive with its target ring legible. Its wingspan may still
  read as a blob at 30 m; the outline shell and warm palette were added blind.
- **THE RIDER IS STILL A RED BLOB FROM BEHIND** — hat, crimson shawl, cream coat, no leg
  cycle. Twenty-two rounds of note, zero progress; it needs a real rewrite, not a tweak.
- **THE FIRST DRAFT LANDS EARLY** (warm-up + 60 m, so ~145 m on a long run and 275 m on run
  1). With four drafts per run and a 1-3 minute run, the second and third breaks may crowd
  the last third. Needs a playtest of the schedule.
- **NO SOUND FOR THE NEW CONTENT.** The hawk has `warn` and `punch`, the mill has nothing of
  its own — a windmill should have a rhythmic creak and a shudder as the paddles pass.
- **THE FEED AND THE WORLD POP-UPS ARE STILL TWO SYSTEMS** and the banner still lands over
  the vanishing point — now with a third overlay (the draft) competing for the same column.
- **STRATA ARE STILL A TOUCH TOO GRAPHIC** at 40 m on the shaded cliff (per-region phase
  offset still not done).
