# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level
(1-3 min): weave across the cars, jump hurdles and tanks, slide under pipes, dodge crate
stacks and steam vents, punch or stomp bandits, hit the loot quota, beat the three score
gates, reach the green gate. 3 hearts, 3 stars, best score in localStorage, level select,
`#all` / `#lvlN` / `#win` / `#lose` hash routes, `window.DBG`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, an optional `slick` and an optional `ground` list. Two pooled Points particle
systems, pooled bullets / bombs / fireballs, Web Audio sfx + wind bed + wheel-clack rhythm
+ a procedural music bed, fixed-offset chase camera, EffectComposer (bloom + grade).
Per-level `PALS[]` re-tints every registered material, light, fog, sky and canyon wall.

## ROUND 1 — bugs, controls, camera, game feel
Camera re-centred; fixed the `S.vx` NaN; real `rearGap`; deck curb; underframes; speed
streaks; bandit telegraph; pause; jump buffer, coyote time, squash/stretch, lateral inertia.

## ROUND 2 — art direction pass
Displaced canyon ribbon; river on the floor; sky dome with baked sun and stars; per-level
palettes; 2048 shadow map; bloom + grade; characters rebuilt; plank/rock/wall textures.

## ROUND 3 — new content
5 new car kinds (coal, oil, drum, box, trestle), the SHARPSHOOTER, whiskey + dynamite,
6 new runs (14 total), the endless LONG HAUL mode, 5 new palettes, level-select tips.

## ROUND 4 — fun and depth
Rebuilt the canyon walls (seamless rock tile + fbm gully displacement); camera reframed
lower and closer; three new deck hazards (HURDLE, STACK, STEAM VENT); the NEAR MISS / AIR
risk engine with bullet-time; three live star gates; FLAWLESS +2500; wheel-clack + boot
audio; grade de-saturated and dithered to kill the rainbow arc.

## ROUND 5 — full playthrough polish (this round)

### The 10 worst problems, as seen in the screenshots
1. **The whole game was brown on brown on brown.** Walls, deck, train, crates, scree and
   the canyon floor were the same warm hue. The play lane separated by value only, and by
   a hair. 100 % of every frame was one colour family.
2. **The vanishing point was a white hole.** The sun halo sprite was 190 units wide and
   0.34-0.50 opacity, plus bloom at threshold 0.82 — everything past ~30 m was a bright
   wash, so you could not see an obstacle before you were on top of it.
3. **Pop-up score text printed on the canyon wall.** Each pop-up projected the *world*
   point that triggered it, so a bag grabbed 30 m up the deck printed "+120" over the rock
   on the far side, and they lived 1.1 s so they hung there.
4. **Crates were blank slabs.** `M.crate` was a flat colour, so a stack read as a big
   untextured tan cube filling a third of the frame.
5. **The hurdles read as floor decals.** A bare plank at y 0.58 with only flat hazard
   stripes on the deck around it — at speed it looked like a paint marking, not a threat.
6. **Long empty runways were still there.** Deck hazards only spawned on `flat` cars at
   62 % — with a 3-deep car mix, half the consist was blank for 40-80 m at a time.
7. **No music at all.** SFX and a wind hiss only; the run had no pulse, so 3 minutes of
   identical deck felt identical.
8. **The menu backdrop was muddy and the rider stood behind the LEVELS button**, with a
   leftover "Learn the deck…" hint printed over the buttons.
9. **Runs 11-13 and the endless card had no tip line**, and the panel's empty stars were
   `#5c3a22` on a brown panel — i.e. invisible. Star gate 3 was also tuned above what a
   clean run reaches, so a win could score zero stars.
10. **Zero audio-visual feedback that the run was escalating** — no lift in anything as
    the star gates were crossed.

### What changed
- **Canyon walls re-coloured and re-lit.** The wall texture is now near-neutral warm grey
  with cool blotches, cool beds and cool fractures; a new `wallTint` on **all 12**
  palettes owns the hue per run (blue-slate, violet, teal, ash…). Vertex value lifted and
  the crest cooled, and a new cool sky-bounce `fill` light keeps the shadowed face
  readable instead of a black cut-out. Scree banks and the causeway embankment derive from
  the same tint at 0.78 / 0.44. The train is now warm rust + brass against cool rock.
- **The play lane always glows.** Deck planks pushed to a hot rust, `M.tankband` (the
  deck-edge trim) is now emissive brass — the lane reads as a lit ribbon in every palette.
- **Horizon fixed.** Sun sprite 58 → 34 (26 at night), halo 190 → 110 at 0.16 / 0.11
  opacity, bloom threshold 0.82 → 0.92, fog pulled from 170-640 to 110-430 (also hides the
  car stream-in). Obstacles 30 m out are now visible.
- **Crates got a real skin**: procedural plank + dark frame + bright X brace + bolt heads.
- **Hurdles got a hazard-striped top face** so they read as objects, and the "open lane"
  marker next to a stack/crate car switched from hazard yellow to green so it no longer
  looks like a threat you have to dodge.
- **Density up and spread out**: deck hazards now spawn on `flat`, `band`, `drum`, `oil`
  and `break` cars from car 3, always at least one per car, +34 % for a second and +22 %
  for a third late in the campaign.
- **Pop-ups re-anchored to the rider** (lateral offset only, `P.z+2.6`), 0.95 s life,
  punch-in scale, hold-then-fade, max 10 alive. They can no longer land on scenery.
- **Music**: a 32-step pentatonic western groove (triangle riff, sawtooth bass, hat tick,
  a fifth layer that joins at ★1) sequenced *from the wheel-clack clock*, so the score can
  never drift from the train. It lifts a semitone per star gate and ducks on menu / pause
  / panel.
- **Menu key-art reframed** — camera moved so the rider sits clear of the buttons, exposure
  raised to 1.24 outside play, and the stale hint is cleared on every mode change.
- **Star curve re-measured** to `d*1.2 + q*70 / d*2.6 + q*170 / d*3.8 + q*250`, empty stars
  lightened to a legible bronze, and tips added for runs 11-13 and the Long Haul.

### Verified with shot.mjs
Zero console errors on the menu, level select, run 1 (sprint / strafe / jump / slide /
punch), runs 9 and 10, both end panels, and a 3 s hold-W session. ~60 fps, 20 cars live.

### Still weak (round 6 starts here)
- **Nobody has played this with a human hand yet.** Density and star gates are still
  arithmetic. A bot holding W now takes a hit inside ~110 m on run 1, which may be too
  harsh for a first-time player — needs a real difficulty pass on runs 1-3.
- **The steam vent has still never been confirmed on screen.** Run 5+ only; needs a
  scripted screenshot before anyone claims it works.
- **The canyon is still two mirrored ribbons.** Asymmetry is only in the lighting now, not
  the silhouette. No drop-off side, no widening, no named set pieces or boss car.
- **No touch or gamepad input.**
- **The sharpshooter has no off-screen warning** and can still be cheesed by standing still.
- **Oil slicks are still subtle** — no stumble animation, short slick.
- **Endless mode is thin**: the same generator plus a speed ramp, no waves or modifiers.
- **No character animation pass**: the run cycle is a leg sine; no lean, no coat sway, no
  punch or slide pose from a still frame.
- **The grade pass still warms the highlights hard**, so the new cool walls come out
  slightly muddy violet rather than slate.
