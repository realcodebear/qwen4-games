# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level
(1-3 min): weave across the cars, jump tanks and broken gaps, slide under pipes, punch or
stomp bandits, hit the loot quota, reach the green gate. 3 hearts, 3 stars, best score in
localStorage, level select, `#all` / `#lvlN` / `#win` / `#lose` hash routes, `window.DBG`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars are streamed 230 m ahead and culled behind; each car owns `obs` (colliders), `items`,
`bands`, `drums`, an optional `slick` and an optional `ground` segment list (trestles).
Two pooled Points particle systems (additive sparks + normal dust), pooled bullets / bombs /
explosion fireballs, Web Audio sfx + a speed-driven wind bed, fixed-offset chase camera,
EffectComposer (bloom + grade) post chain. Per-level `PALS[]` art direction re-tints every
registered material (`TINT[]`), the lights, fog, sky and sun sprites.

## ROUND 1 — bugs, controls, camera, game feel
Camera re-centred; fixed the `S.vx` NaN; player no longer blinks during invulnerability; deck
curb; real `rearGap` that sprint opens and brake closes; underframes/handrails; speed streaks;
bigger loot; fairer crate colliders; bandit telegraph; pause screen; jump buffer, coyote time,
squash/stretch, lateral inertia.

## ROUND 2 — art direction pass
Canyon rebuilt as a displaced heightfield ribbon; river moved to the canyon floor; new sky
dome with baked sun glow, stars and parallax clouds; per-level palettes; 2048 shadow map with a
low sun and a trailing rim fill; bloom + grade post chain; hero and bandits rebuilt as
characters; plank/rock/wall textures; railway-kit HUD.

## ROUND 3 — NEW CONTENT (this round)

### The 10 worst problems, as seen in the screenshots
1. **The canyon was a brown tube.** `WALLX=33` with 50 m walls filled 90 % of the frame; no sky,
   no river, no depth. Every shot was two brown sheets meeting the train.
2. **The train had no ground.** A 6.6 m embankment under the deck meant the canyon floor and the
   river were visible right beside the wheels, so the train read as a plank over a canal.
3. **Bandits you had already passed became giant foreground blockers** — a black hat filling the
   right half of the frame, because nothing was culled once it was behind the player.
4. **Death was instant and chained.** 3 hearts gone in 2.5 s on level 8: `inv` 1.9 s plus a 2 m
   backward shove that put you straight into the next obstacle.
5. **Level names and hazards were pure repetition.** 8 levels, 5 car kinds, all chosen from a
   random pool — no new idea after level 3, so runs 5-8 were "the same thing, faster".
6. **No pickups, no abilities, no recovery.** Loot and gold were the only items; a lost heart was
   gone for the run, so there was no risk/reward decision and no reason to take a lane.
7. **Hazards had no shared visual language.** The green "slide" bar, the crate chevron and the
   tank hazard stripes were three unrelated cues; the floating green bar read as a random line.
8. **Nothing was destructible and nothing moved.** Every obstacle was static set dressing, so
   punching was only useful against bandits.
9. **The wall texture repeated identically for 2.2 km** and read as draped fabric; no per-region
   variation, no crevice shading.
10. **The bottom progress bar was 13 px, half-transparent and unreadable**, and the level-select
    cards showed no hint of what a run actually contains.

### New content added
- **5 new car kinds.** `coal` — a lumpy heap you must jump (`LUMP` displaced icosahedron + glinting
  shards). `oil` — a slick that removes your grip: slow to turn, slow to stop, camera roll, skid
  sfx and sheen. `drum` — rolling barrels that travel down the deck at you; punch one to blow it
  up (+180, combo) or dodge. `box` — a dark boxcar with a slide-under door, lanterns inside and a
  bonus bag, so the tunnel is worth entering (and jumping inside hits the roof). `trestle` — two
  deck stubs over an 11 m hole carried on real viaduct towers that run down to the canyon floor.
  `groundAt()` now reads a per-car `ground` segment list so trestles actually have holes.
- **A second enemy: the SHARPSHOOTER** (levels 10 and 13). Olive duster, wide brim, long rifle.
  He holds his ground, paints a red **laser sight** for 0.85 s with a brightening muzzle glint,
  then fires a pooled bullet at chest height. Slide under it, jump it, or punch it out of the air
  (+90 DEFLECT). He also shuffles to keep you in his arc.
- **Two new pickups.** Whiskey flask = +1 heart (up to 4, green flash + heal chord). Dynamite =
  +1 bomb, thrown with **E**: an arcing throw that detonates on impact or after 1.5 s, clearing
  every obstacle, bandit and barrel in a 5.6 m radius with a fireball, shockwave ring, point-light
  flash, chunks, camera shake and hit-stop. Obstacles keep a `hide` mesh list so a smash actually
  removes the thing you hit.
- **6 new runs, 14 total.** The difficulty curve now *introduces* each mechanic instead of just
  speeding up: 6 Coal Dump (coal + oil), 7 Lantern Night (drums), 8 Boxcar Line, 9 Trestle Ridge,
  10 Sharpshooters, 11 Narrow Iron, 12 Canyon Run, 13 The Last Drop. Levels 1-5 are untouched.
- **A bonus mode: THE LONG HAUL** (endless). Unlocked by finishing run 13 (or `#all`). The consist
  accelerates with distance, every 500 m is a checkpoint bonus + a dynamite resupply, the score is
  the score and the best distance/score is saved. Stars at 600 / 1400 / 2500 m.
- **5 new palettes** (jade gorge, ash fall, silver night, ember night, +1) so runs 9-13 are not
  all the same red dusk.
- **Level-select cards now carry a one-line tip** naming the new mechanic, 5 columns, scrollable,
  and the endless card is visually distinct.

### Fixes
1. Canyon widened `WALLX` 33 → 64, floor lowered -42 → -58, walls re-noised with a per-column tone
   and **baked crevice/ledge vertex colours** so the 2.2 km sheet finally varies.
2. Embankment widened to 18 m and darkened: the train rides a real causeway, the canyon floor and
   river are now 20 m+ away and read as depth. Boulders/mesas/cacti pushed out and shrunk.
3. Bandits are hidden once the player has run past them — no more giant hats in the lens.
4. `inv` 1.9 → 2.4 s, the post-hit backward shove cut 2.0 → 1.1 m, late-level speeds pulled back
   (27 m/s max instead of 30) so a hit is survivable and the run is a run.
5. Popups are de-conflicted: they no longer stack on the same pixels.
6. Speed/sun halo reduced (it was a 300-unit white wash over the whole frame), bed tint fixed for
   night, `GUST!` chip now actually turns off when the gust ends.
7. HUD: DYNO chip with the `[E]` key, endless-aware loot/dist/bar, bigger readable bottom bar.
8. Start screen rewritten for the new content; idle camera reframed to a three-quarter shot with
   the rider clear of the buttons; menu scrim darkened for legibility.

### Verified with shot.mjs
Zero console errors on the plain start, `#all`, `#lvl9/10/11/13`, endless, the win panel, the lose
panel, the level-select screen, and a full play session with sprint/strafe/jump/slide/punch/throw.

### Still weak (round 4 starts here)
- **The canyon still reads as draped fabric up close.** The vertex colours help at distance but the
  wall still has no normal/roughness map and the strata are one long repeat.
- **The embankment is a big flat slab.** It needs a rock face, not a textured box — a displaced
  ribbon like the walls, or scree/riprap along its shoulders.
- **Nobody has finished a run with a keyboard yet.** Balance is still arithmetic. The bot dies at
  150 m on run 13; a human will do better but the star thresholds and loot quotas are guesses.
- **No touch/gamepad input.**
- **Audio has never been heard.** The new boom/shot/throw/heal cues are set by node graph only.
- **The sharpshooter has no off-screen warning** — if he is behind you or in a boxcar you get shot
  with no cue. Also he never ducks or relocates, so he is easy to cheese once you learn the rhythm.
- **Oil is not very felt.** The grip loss is subtle at speed; it needs a visible stumble animation
  and a longer/skinnier slick to be a real obstacle.
- **The boxcar interior is still bright enough to see** — the "dark tunnel" idea is only half done;
  it wants a real light cutoff or an interior fog volume.
- **Endless mode is thin**: it reuses the run generator with a speed ramp. No escalating wave
  structure, no modifiers, no milestone set pieces.
