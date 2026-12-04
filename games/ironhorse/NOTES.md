# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level
(1-3 min): weave across the cars, jump hurdles and tanks, slide under pipes, dodge crate
stacks and steam vents, punch or stomp bandits, hit the loot quota, beat the three score
gates, reach the green gate. 3 hearts, 3 stars, best score in localStorage, level select,
`#all` / `#lvlN` / `#win` / `#lose` hash routes, `window.DBG`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars are streamed 230 m ahead and culled behind; each car owns `obs` (colliders), `items`,
`bands`, `drums`, `vents`, an optional `slick` and an optional `ground` segment list.
Two pooled Points particle systems, pooled bullets / bombs / fireballs, Web Audio sfx +
a speed-driven wind bed + a wheel-clack rhythm, fixed-offset chase camera, EffectComposer
(bloom + grade). Per-level `PALS[]` re-tints every registered material, lights, fog, sky.

## ROUND 1 — bugs, controls, camera, game feel
Camera re-centred; fixed the `S.vx` NaN; real `rearGap`; deck curb; underframes; speed
streaks; bandit telegraph; pause; jump buffer, coyote time, squash/stretch, lateral inertia.

## ROUND 2 — art direction pass
Displaced canyon ribbon; river on the floor; sky dome with baked sun and stars; per-level
palettes; 2048 shadow map; bloom + grade; characters rebuilt; plank/rock/wall textures.

## ROUND 3 — new content
5 new car kinds (coal, oil, drum, box, trestle), the SHARPSHOOTER, whiskey + dynamite,
6 new runs (14 total), the endless LONG HAUL mode, 5 new palettes, level-select tips.

## ROUND 4 — fun and depth (this round)

### The 10 worst problems, as seen in the screenshots
1. **The canyon walls were striped curtain fabric.** Hard full-width sedimentary bands,
   a smooth 13-row surface, one long repeat and no surface relief. 60 % of every frame.
2. **The camera sat too high and too far back.** The rider was a small figure at the bottom
   of a vanishing-point tunnel; you could not read the deck 20 m ahead.
3. **Long empty runways.** A flat car carried no obstacle at all, so half the deck was blank
   and the run had no rhythm — nothing to do for 40-80 m at a time.
4. **No risk/reward.** The safe middle lane scored the same as threading a hurdle at speed.
   Nothing rewarded skill, so optimal play was to do nothing.
5. **No mid-run goal.** The only numbers were loot and score; there was no answer to
   "am I doing well?", so a run had no arc and no reason to push.
6. **The combo was invisible.** It decayed silently and the multiplier was a text string;
   you could not feel the chain slipping away.
7. **The train made no train sound.** The audio bed was a hiss; no wheel rhythm, no boots.
8. **No clean-run reward.** Three hearts was a passive stat, not a challenge you could chase.
9. **The end panel did not say what to chase next**, so there was no "one more try" hook.
10. **The sky gradient banded into a rainbow arc** across the top of the frame in several
    palettes (grade pass over-saturating an 8-bit gradient).

### What changed
- **Canyon walls rebuilt.** New seamless 512 rock tile (wavy beds with wrap copies, lit
  ledge lips, 100+ vertical erosion fractures, three scales of pitting) used as both
  `map` and `bumpMap` (bumpScale 2.6). Geometry densified 260x13 -> 560x30 with an fbm
  gully/buttress displacement carved into the face, per-vertex crevice shading, warm
  low beds / cool crest, and a 0.84 value drop so the lit deck and the rider always pop.
- **Camera reframed**: y 4.05 -> 3.15, z -6.7 -> -5.5, look-at 1.15 -> 1.55, FOV 58 -> 64
  with a bigger speed punch (+7 on sprint). The deck ahead is now readable.
- **Three new deck hazards** so a flat car is never empty (density scales with the run:
  62 % base, +24 % mid, +18 % late): HURDLE (rail across the deck — jump it),
  STACK (three crates on one side — dodge it, the other lane stays open) and
  STEAM VENT (run 5+): a nozzle that glows and hisses for 0.6 s, then blasts the near
  half of the deck for 0.7 s. Take the other lane or time it.
- **NEAR MISS / AIR system** — the risk engine. Brushing within 1.9 m of a collider pays
  CLOSE! +70, clearing one in the air pays AIR! +180, both add combo, sparks, shake and a
  short bullet-time (time scale dips to 0.42-0.58 and eases back). Ten close calls in a
  run pays DAREDEVIL +600.
- **Three star gates per run**, shown live as pips under the score with a countdown to the
  next one. Crossing a gate fires a chime, a gold flash, a burst and a shake. Stars now come
  from the score gates (not just loot+hearts); missing the loot quota caps you at two.
- **FLAWLESS +2500**: a HUD chip that is live for the whole run and flips to LOST the
  moment you are hit. A clean win gets a special panel title.
- **Audio**: a wheel-clack rhythm locked to train speed, boot taps on the planks, plus
  whoosh / air / steam / star chime cues on the new systems.
- **Grade pass** de-saturated (1.10 -> 1.04) and dithered harder — the rainbow arc is gone.
- **Combo timer bar** under the score, and the level-select cards now print the target score.
- Start screen rewritten around the new scoring; the hint line no longer sits on the bar.

### Verified with shot.mjs
Zero console errors on the menu, level select, levels 1/2/3/5/7/9/10, a full play session
(sprint, strafe, slide, punch, win) and both end panels. `DBG.cnt()` confirms hurdles,
stacks and vents are spawning.

### Still weak (round 5 starts here)
- **Nobody has played this with a keyboard yet.** The density numbers are arithmetic; a
  bot holding W dies at ~160 m on run 10. The star gates are estimated, not measured.
- **The steam vent has never been seen in a screenshot** — `DBG.haz()` kept returning -1
  even though `DBG.cnt()` counts vents, so it is unverified visually and possibly unfair.
- **The whole palette is still brown on brown.** The walls are darker now but the deck, the
  train and the canyon are the same hue; the play lane pops by value only.
- **Set pieces / level identity**: every run is still a random pool of car kinds. There is
  no named gauntlet, no boss car, no scripted moment — variety comes from mixes only.
- **No touch or gamepad input.**
- **The sharpshooter still has no off-screen warning** and can be cheesed.
- **Oil slicks are still subtle** — no stumble animation, short slick.
- **Endless mode is thin**: run generator + a speed ramp, no waves or modifiers.
- **No music**, only sfx and a wind bed.
