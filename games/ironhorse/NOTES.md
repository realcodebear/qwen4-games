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
- R1-R5: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, SHARPESHOOTER,
  6 runs, endless LONG HAUL; HURDLE/STACK/VENT, NEAR MISS + bullet-time, live star gates.
- R6-R9: legibility, dust-chase sign, slide, camera rig; art direction, WALLX 31, level
  select; TORN DECK, SWINGING WRECK, BULL, THROWER, endless WAVES, results crane;
  WARM-UP ZONE, four STAGES per run, RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, pop-up cap; wall UV retile, cliff vertex-colour fix;
  SHADOWS FIXED, plank deck, PMREM env, motes + light shafts, brass HUD.
- R13: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, 3 new runs (17-19), medal scorecard.
- R14: WANTED RIDERS (bounty board), outfit unlocks, time medals, named combo tiers.
- R15: gorge mid-distance layer, opening runs lengthened, distance-spaced bounty riders,
  `DBG.auto` bot, real fps counter, menu reframed.
- R16: gamepad + touch input, wider run rail with stage ticks, single banner queue.
- R17: ART/LIGHTING PASS — metric rock tiles, fbm grain, sun-dominant lighting, dust fog,
  the rider's back restored, speed lines below the lens, two-instrument HUD, real screens.
- R18: THE CATTLE CAR (steers that paw then CHARGE; BOLT / BULL-DOGGE), THE IRONCLAD
  (a punch rings off; stomp or dynamite only), runs 20-21, `pal:` override, bandit value
  separation, banner ribbon.
- R19: camera push-back so 45 m of deck is readable; car ENDS made legible (void, sills,
  chevrons, end marking); the rider's black-cross back replaced by a crimson cape; grade
  highlight shoulder; loot sack dark burlap + outline; new sfx; mid-run difficulty ramp.

## ROUND 20 — PLAYTHROUGH POLISH

### The 10 problems I saw, and what I did about each
1. **THE RUN RAIL WAS A VIDEO SCRUBBER.** One 66 %-wide black rounded rectangle, a thin
   orange fill, a tiny emoji and two labels underneath. It is now a narrow brass rail with
   a sleeper pattern, the level name and distance ABOVE it, a gate flag at the finish and
   the train marker on the rail.
2. **THE RAIL'S STAGE TICKS LIED.** They were pinned to 25 / 50 / 75 % in CSS while the
   stages actually fire on `stBase + n*(dist-stBase)/4`. The flags are now drawn from the
   real schedule (`S.stageD`), named S1-S4, and turn green once passed.
3. **THE BANNERS WERE CREAM TYPE ON A CREAM SKY.** "ALL THREE STARS!" and "CRASH!" landed
   on the sunlit vanishing point and read as nothing. They are a real ribbon now: a dark
   plate, brass keyline and a hard drop shadow, legible over sky, cliff and deck alike.
4. **THE LEVEL SELECT WAS CLIPPED.** The heading sat on the top edge and RUN 21 + THE LONG
   HAUL were cut in half — 22 cards of three different heights do not fit 720 p and
   nothing could scroll. Cards are a uniform height, tips are clamped, and the grid is a
   real scroll area. A run's best score now sits beside its `*` target on one line.
5. **THE RESULTS PANEL WAS TYPE ON A SUNSET.** The top half (tag, title, star row, run
   stats) washed out to cream-on-cream; only the scorecard card was legible. The panel
   carries its own scrim now and the empty stars have a stronger outline.
6. **THE MENU HAD NO REPLAY HOOK.** A best score was stored per run and shown nowhere but
   a level card. The menu now names the next run you can ride and your best on it, with
   the star target you have to beat — a number to chase every time you press RIDE.
7. **THE OUTFIT SWATCHES WERE UNREADABLE** on the key art at 0.45 alpha. They sit on a
   console plate at 0.68 now.
8. **A CRATE STACK WAS DARK WOOD ON A DARK DECK** — the least legible object in the game
   at 40 m. Stacks carry two pale painted bands and read against the planks from a wagon away.
9. **THE BRIDGE ABUTMENTS ATE A QUARTER OF THE FRAME.** They sat at x = 20-25 m in a 31 m
   gorge, 11-17 m across and 0.36-0.66 in value: every 330 m a dark slab punched into the
   middle distance at the lens. Pushed back into the cliff face, narrowed, lifted out of
   the eyeline and lightened. The frame finally breathes.
10. **THE FRAME RATE DIPPED TO 47-55 fps IN THE MIDDLE OF A RUN**, and the difficulty ramp
    was killing the first run: from 55 % of ANY run a third hazard could land in every
    wagon, and the bot could not pass 531 m of the 820 m tutorial. The ramp is now scaled
    by run index (run 1 never gets the third hazard), run 1's warm-up is 300 m, and the
    shadow map is 1536 instead of 2048. The bot now reaches 698 m and the frame holds
    58-61 fps.

### Also this round
The default outfit was paper white (0xf2e6cd) standing in front of cream canyon walls, so
the rider dissolved into the background at every distance. RAW CANVAS is now two values —
a bone duster over a dark leather skirt — and keeps a silhouette against the brightest
part of the palette.

### Verified with shot.mjs (zero console errors on every shot)
Start screen, the menu next-run pill, level select (all 22 cards), a full bot run of run 1
(60 s, 58-61 fps, dies at 698/820 m), the win panel and the lose panel.

### Still weak (round 21 starts here)
- **THE NEAR WALLS ARE STILL FLAT MASSES.** Pushing the abutments back helped the frame a
  lot but the shaded (+x) cliff is still a smooth cream plane with no relief in the last
  20 m, and the near-left cliff is a smooth dark mass. The wall needs real near geometry:
  ledges the camera can read as parallax, not another vertex-colour trick.
- **NO NEW VERB IN THREE ROUNDS.** Still no mid-run DECISION beyond "dodge left or right":
  no risk/reward line down the deck, no build. A boon draft at each STAGE break (+1 heart /
  double dyn / x2 loot value / faster adrenaline) remains the obvious next system.
- **THE BOT STILL DOES NOT FINISH A RUN.** 698/820 m is much better than 531 m but nobody
  has watched a human complete run 1 either, and the ironclad / cattle car are still
  unplayed by a real player.
- **THE HUD IS STILL ELEVEN CHIPS.** Consolidating the top-left cluster (hearts / loot /
  K.O. / bounty / ADR / DYNO / FLAWLESS / WARM-UP / stage) into two meaningful groups was
  not attempted; the "SPRINT" pace pill duplicates the W key.
- **THE FEED AND THE WORLD POP-UPS ARE TWO SYSTEMS SAYING THE SAME THING** and a burst of
  them still stacks four pills in the bottom-left corner.
- **MEDALS ARE STILL ONLY SHOWN, NEVER SPENT.** Outfits are the only star sink.
- **THE MID-DISTANCE STILL HAZES OUT** on the amber palettes (pal 3 / pal 9) — unchecked.
