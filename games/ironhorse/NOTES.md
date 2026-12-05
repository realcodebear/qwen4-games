# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks, jump the gun-car burst, punch or stomp
bandits, BOLT loose longhorns over the side, STOMP the ironclads, hunt the WANTED riders,
spend ADRENALINE, hit the loot quota, beat the three score gates, reach the green gate.
3 hearts, 3 stars, a rank letter, a time medal, best score in localStorage, 5 rider
outfits, 21 runs + endless LONG HAUL, level select, `#all` / `#lvlN` / `#win` / `#lose` /
`#lvlN+kind` / `#adr`, `window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, `crit` (steers), an optional `slick`, `ground`, `lip`
(`groundAt(z,x)`) and `pal` (a run may name its own palette). Pooled Points particles +
rings, pooled bullets/bombs/grenades, Web Audio sfx + wind bed + wheel clacks + music bed,
chase camera, composer, per-level `PALS[]`. World spans Z0=-300..Z1=3050. `DBG.auto(on,
level)` is a real bot player; `auto:<ms>,<lvl>,<every>` in shot.mjs walks a consist.
`DBG.mk(kind)` builds one wagon of any kind right in front of the lens (test aid).

## OLD ROUNDS (compressed)
- R1-R5: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, SHARPSHOOTER,
  6 runs, endless LONG HAUL; HURDLE/STACK/VENT, NEAR MISS + bullet-time, live star gates.
- R6-R9: legibility, dust-chase sign, slide, camera rig; art direction, WALLX 31, level
  select; TORN DECK, SWINGING WRECK, BULL, THROWER, endless WAVES, results crane;
  WARM-UP ZONE, four STAGES per run, RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, pop-up cap; wall UV retile, cliff vertex-colour fix;
  SHADOWS FIXED, plank deck, PMREM env, motes + light shafts, brass HUD.
- R13: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, 3 new runs (17-19), medal scorecard.
- R14: WANTED RIDERS (bounty board), outfit unlocks, time medals, named combo tiers.
- R15: gorge mid-distance layer, opening runs lengthened to 45-80 s, wanted riders placed
  by fraction of distance, `DBG.auto` bot, real fps counter, menu reframed.
- R16: gamepad + touch input, wider run rail with stage ticks, single banner queue.
- R17: ART/LIGHTING PASS — world-metric square rock tiles, sine stripe grain replaced by
  fbm, sun-dominant lighting (night runs kept bright), dust-not-milk fog, the rider's back
  restored (black vest box gone), buttresses capped, speed lines moved below the lens,
  the HUD rebuilt as two console instruments, menu + level select made real screens.

## ROUND 18 — NEW CONTENT: THE CATTLE CAR + THE IRONCLAD

### The 10 problems I saw, and what I did about each
1. **THE GAME HAD NO NEW VERB IN FIVE ROUNDS.** Fixed with a whole new animal system.
2. **THE BANDITS ARE STILL DARK BLOBS** (M.band 0x2a2c3e on a dark deck = silhouette).
   Every bandit now wears a sun-bleached shirt panel and a pale hat band: three values
   (dark hat / cream shirt / red bandolier) instead of one dark mass.
3. **THE STAGE BANNER IS A DARK PLATE ACROSS THE MIDDLE OF THE FRAME** at the exact moment
   you must read the next obstacle. It is now a soft radial ribbon: no rectangle, no hard
   edge, 31 px, capped at 640 px wide, tucked under the two HUD rows.
4. **THE NEW RUNS INHERITED THE BLOOD-DUSK PALETTE BY INDEX** (everything magenta, no read).
   A level may now carry `pal:`; Cattle Drive runs in late-afternoon amber, the Armour
   Train in ember night. Verified against a shot: the same wagon is unreadable in one and
   obvious in the other.
5. **THE LONGHORN WAS A WHITE BOX WITH LEGS** on its first draft. The body is now a scaled
   sphere barrel with a squared rump, a shoulder hump, a spine ridge, a tufted tail, a
   brass neck bell, a red collar, torus horns and coat patches; the cream is darker so it
   does not blow out; the animal is 1.2x.
6. **THE CATTLE CAR DID NOT LOOK ENCLOSDED.** Stalls are now three rails (painted, rust,
   rust) + 1.5 m bars every 1.35 m + iron corner posts at both ends, outside the deck edge
   so the rider never clips one.
7. **A FOE YOU CAN ONLY PUNCH WAS THE WHOLE FIGHT.** THE IRONCLAD: riveted bright-steel
   plate, pauldrons, helm and gauntlet. A punch RINGS OFF (sparks, CLANG! STOMP HIM,
   1.3 s stagger, no kill); a stomp or a dynamite blast drops him for 620 x combo.
8. **THE BOT DIED ON THE NEW RUNS** because it treated every foe as punchable and every
   steer as scenery. It now threads ironclads and jumps or sides-steps charging steers.
9. **THE RESULTS PANEL PRINTS "0s RUN" AND AWARDS GOLD TIME** on an instant win. Sub-second
   runs now print `<1s` and are never medalled.
10. **NO WAY TO LOOK AT A RARE WAGON.** The streamer is random, so `+cat` often found
    nothing and I was screenshotting the wrong car for three rounds' worth of attempts.
    `DBG.mk(kind)` clears the deck ahead and builds that wagon 40 m out.

### What shipped
- **THE CATTLE CAR** (`cat`): slatted stock car, straw bedding, feed trough, hazard
  chevrons, and 1-2 LONGHORNS loose on the deck. They GRAZE (mill about a patch), PAW
  (head drops, hoof dust, brand glow, 0.8 s telegraph) then CHARGE your lane for 1.35 s at
  7.4 m/s with a dust rooster tail and screen shake. Contact is a GORE: a hard sideways
  shove into the rail plus a heart, not an instant kill. Jump them (peak 2.6 m, they are
  1.5 m), side-step them, or punch one — **BOLTED! +260** sends 60 kg of longhorn tumbling
  over the stall side into the canyon; land on its back for **BULL-DOGGE! +320**.
- **THE IRONCLAD** (`iron`) as above, plus a steel-particle burst and PLATE DOWN! pop-up.
- **TWO NEW RUNS** — RUN 20 *Cattle Drive* (2.1 km, amber afternoon, cattle + ironclads)
  and RUN 21 *The Armour Train* (2.38 km, ember night, gun cars + rotten decks + cattle +
  ironclads + trestles). Campaign is now 21 runs / 63 stars; the LONG HAUL mix and foe
  table picked up both new pieces.
- **PAL OVERRIDE** (`pal:` on a level, applied in `startLevel`).
- **BANDIT VALUE SEPARATION** and the **banner ribbon** above.

### Verified with shot.mjs (16 screenshots this round, zero console errors everywhere)
Cattle car up close in the new palette, the charge telegraph, the gore knock-back, level
select showing 21 runs / 63 stars with the two new tips, run 1 played by the bot to 450 m
at 60 fps, the new stage ribbon mid-run, and the win panel with the `<1s` fix.

### Still weak (round 19 starts here)
- **THE STEERS ARE STILL SMALL IN FRAME.** They read at 20 m but at 50 m a charging steer
  is a smudge on a bright deck. They need a stronger silhouette signal (a taller head-up
  pose, a bigger brand glow, or a hoof-dust plume you can see from further back).
- **THE MIDDLE DISTANCE WASHES OUT ON THE AMBER PALETTES.** On Cattle Drive the deck from
  60-150 m goes near-white; the fog is too bright for pal 3 / pal 9 at close range.
- **THE DECK STILL READS AS A BOARDWALK** from the play camera (no wheels/bogies visible;
  on the list since round 12 and only half fixed by the R16 end-cap work).
- **THE NEAR-LEFT WALL IS STILL A SMOOTH MASS** with no near-field relief.
- **THE LOOT BAG STILL READS AS A PALE BALLOON** at 30 m despite the R13 lathe sack.
- **THE ROCK BRIDGE IS STILL A FLAT-SHADED SLAB.**
- **THE BOT STILL DIES AROUND 400 m ON RUN 20** (pipes and crates, not the new content) —
  the difficulty curve has still never been tuned against a competent player.
- **MEDALS ARE STILL ONLY SHOWN, NEVER SPENT.** Outfits are the only sink.
- **NO SOUND FOR THE NEW CONTENT**: a lowing steer and a steel clang would sell both.
- **THE IRONCLAD IS UNTESTED BY A HUMAN.** Nobody has played a full run with one yet.
