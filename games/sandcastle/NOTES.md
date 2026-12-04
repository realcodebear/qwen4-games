# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. Crabs, hermit crabs, gulls, armoured **shellbacks** and
tunnelling **sandworms** burst from burrows and march on your sandcastle; you place sand walls,
bucket cannons (water drops), beachball mortars (AoE), shade parasols (slow), **sun ray lenses**
(continuous armour-piercing beam) and **crab traps** (ground snares) to stop them.
Fixed self-framing orbit camera over a fully 3D island.

- Hook (10 s): burrows rumble, crabs pop out, you slap your first cannon into the sand.
  Build countdown + "call wave early for bonus shells".
- Core loop: **12 beaches**, 3-6 waves each, shell economy, 3 tower upgrades, 1-3 stars by castle HP.
- Debug hashes: `#all` unlock, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, place, give, spawn, skip, win, lose, state, towers, foes, beam, proj) drives shot.mjs.

## Rounds before marathon-sandcastle-R04
- **R00** built the game (3 towers, 4 enemies, wall-blocking AI, predictive lobs, pooled
  particles/chunks/rings/floats, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop).
- **R01** bugs + feel: real camera rig, sticky build selection, tower select/upgrade/sell/pause/2x,
  ghost footprint + range + keep-out, HP bars, occlusion "!" markers, bigger models, sky dome.
- **R02** art direction: shader ocean (depth ramp, breakers, wash, glitter), 512 px sand + bump map,
  damp-sand gradient, warm sun + PMREM environment, ACES, rebuilt castle/palms/burrows, signboard HUD.
- **R03** content: **shellback** (armoured) + **sandworm** (tunnels, bursts out) enemies; **sun ray**
  beam tower + **crab trap** tower; beaches 9-12 (ARMOR / WORMS / EVERYTHING / FINAL); camera re-fit;
  sea crests + caustics; rebuilt burrows; crab leg stride; status tints; 6-card build bar.

## Round 4 (this round) — FUN, DEPTH, REWARDS
### The 10 worst problems I saw in shot.mjs screenshots
1. **All 6 towers were available on beach 1.** With 135 shells and a 130-shell sun lens in the bar,
   the first beaches were a solved puzzle and there was nothing to work towards. No unlock curve.
2. **No goal, no progress, no score.** The only HUD facts were "castle 100%" and "N enemies left".
   Nothing told you how long the beach was, which wave you were on out of how many, or what a good
   run looked like — so there was no reason to replay a beach.
3. **The camera cropped the island.** The fit used `r=9.8` for the near shore, so the whole near
   half of the beach sat under the build bar in every screenshot. It read as a broken coin.
4. **The wave-countdown pill overlapped the build cards** ("Wave 1 in 13s" / "Call now" painted
   straight over the Beachball Mortar card).
5. **The beach face cylinder is `DoubleSide`, so from the 45° gameplay camera the far inner wall
   shows through the island as two hard dark-brown wedges** on the far shoreline, every single shot.
6. **The game is silent except for blips.** No surf, no wind, no music — the "beach" has no sound
   of a beach, and a 3-minute level has no soundtrack at all.
7. **The end panel showed no score, no bonus and no best.** `save.best` existed but was never
   written to the panel, so beating your own run was invisible.
8. **Level cards were 12 identical grey slabs.** No best score, no gold badge, no sense of a
   campaign being finished — only stars.
9. **Losing a tower had no consequence anywhere.** No counter, no warning, no penalty in the score,
   so selling/rebuilding cost-free was strictly optimal.
10. **Beach 1 was trivially easy and unmeasured** — 5 crabs, 135 shells, two cannons and nothing
   happened; the first 90 seconds taught nothing.

### What changed
- **Tower unlock curve.** `LEVELS[i].av` now gates the build bar: 1-2 wall+bucket, 3 +mortar,
  4 +parasol, 5-8 +sun ray, 9-12 +crab trap. Locked cards are greyed with a `B<n>` badge and the
  "beach it unlocks on"; clicking or pressing the key plays a *nope* and names the beach. Every new
  tool now arrives as a **reward**, and each beach is fought with a different toolkit. `#all` bypasses.
- **Score + medals.** `levelScore()` = kills x14 + castle% x8 + leftover shells + 150 for losing no
  tower + up to 160 for calling waves early (early-call bonus raised 3/s -> 4/s so speed is worth
  something). Saved as `save.best[i]`; a **GOLD SANDBOX** badge is saved for a 100%-integrity win.
  End panel now shows SCORE, the bonus chips, GOLD, and a pulsing **NEW BEST SCORE!**.
- **Mission HUD.** New left-hand mission strip: `GOAL · survive N waves` plus a live
  `● GOLD RUN · keep 100%` / `GOLD LOST · castle at N%` chip and a `TOWERS LOST` warning. New
  **wave dots** under the integrity bar fill as waves clear, so the beach has a visible length.
- **Ambience engine.** A looping Web Audio bed built from one 3 s noise buffer: LFO-pumped surf
  wash, a band-passed spray hiss and a warm wind body, plus a slow pentatonic triangle-wave loop
  over a 4-chord cycle that gets slightly louder as the wave gets busier. `M` or the ♪ button mutes.
- **Camera re-fit.** All 20 shoreline fit points now run from `r=14.1` (far) to `r=10.6` (near) and
  the frame bounds are `x ±.96`, `y +.74 / -.62`, so the whole island — every burrow on the sides —
  stays on screen instead of hiding under the HUD.
- **Layout fixes.** Wave countdown moved from `bottom:106` to `bottom:140` (clear of the cards),
  the hint to `bottom:184`. `towersLost` is now tracked on tower death, `earlyCalls` on early call.
- Verified with shot.mjs: menu, level select, beach 1 build/combat, beach 5 (5 towers + locked trap),
  beach 12 with all 6 towers and 7 enemies (60 fps), win panel with score/gold/new-best, lose panel —
  **zero console errors**.

### Still weak (honest list for round 5)
- **Draw calls hit ~950 on beach 12.** Still the top perf task: bake the static crab/gull parts into
  one merged mesh per enemy and keep only legs/claws separate.
- **The dark-brown wedges on the far shoreline (problem 5) are still there.** I tried making the
  beach face `FrontSide` with a wet gradient map — it did not remove them, so they are probably not
  that mesh. Next round: bisect by hiding `face`, `wet`, `shine` and `shelf` one at a time, or just
  replace the cone with a real sloped ring geometry that cannot be seen from above.
- **Beach 1 is still far too easy** (problem 10). The unlock curve makes it *shorter* but I did not
  re-tune the wave data: 135 shells, 5/9/8 crabs. Needs a real pass with counts and start shells.
- **The score rewards banking shells** (leftover shells score 1:1). A player who builds nothing and
  calls waves early can score well. Should weight kills and integrity higher, or score on shells
  *spent* as well.
- **No wave preview.** You still cannot see what is coming next wave before you commit your shells;
  the old `#sub` text is generic. An "INCOMING: 9 crabs, 4 hermits" chip with icons would fix it.
- **The sea still eats ~45 % of the frame** and reads as flat blue paper at gameplay distance; the
  island could be framed tighter now that the fit is honest.
- **Crabs are still small pink blobs** with googly eyes; from 45° the silhouette does not read as a
  crab. Parasol is still a flat pink pinwheel; the mortar still reads as a yellow bucket.
- **Balance of beaches 9-12 is still untested at real time** (headless runs at ~50 % clock).
- **No worm telegraph on the sand** other than particles, and the **trap still has no reload** loop.
- **Ambience is one static loop.** No intensity change per beach, no boss sting, no duck on pause.
