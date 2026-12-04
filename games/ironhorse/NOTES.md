# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level
(1-3 min): weave across the cars, jump hurdles and tanks, slide under pipes, dodge crate
stacks and steam vents, punch or stomp bandits, hit the loot quota, beat the three score
gates, reach the green gate. 3 hearts, 3 stars, best score in localStorage, level select,
`#all` / `#lvlN` / `#win` / `#lose` hash routes, `window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, an optional `slick` and an optional `ground` list. Pooled Points particles +
pooled impact rings, pooled bullets / bombs / fireballs, Web Audio sfx + wind bed +
wheel-clack rhythm + a procedural music bed, chase camera, EffectComposer (bloom + grade).
Per-level `PALS[]` re-tints every registered material, light, fog, sky and canyon wall.

## OLD ROUNDS (compressed)
- **R1** camera re-centred; `S.vx` NaN fixed; real `rearGap`; deck curb; underframes;
  speed streaks; bandit telegraph; pause; jump buffer, coyote time, squash/stretch.
- **R2** art pass: displaced canyon ribbon, river, sky dome, per-level palettes, 2048
  shadows, bloom + grade, rebuilt characters, plank/rock/wall textures.
- **R3** content: coal, oil, drum, box, trestle cars, the SHARPSHOOTER, whiskey + dynamite,
  6 new runs (14), the endless LONG HAUL, 5 new palettes, level-select tips.
- **R4** fun: canyon walls rebuilt (tile + fbm gullies), camera reframed, HURDLE / STACK /
  STEAM VENT, the NEAR MISS + AIR risk engine with bullet-time, 3 live star gates,
  FLAWLESS +2500, wheel-clack + boot audio, dithered grade.
- **R5** legibility: cool wall tint on all 12 palettes, horizon/halo/bloom pulled back,
  crate + hurdle skins, hazard density spread over 5 car kinds, pop-ups re-anchored to the
  rider, a clack-sequenced western music bed, star curve re-measured, menu re-framed.

## ROUND 6 — bugs, controls, camera, game feel

### The 10 worst problems, as seen in the screenshots
1. **The canyon was two black slabs.** The sun sat almost straight down the gorge
   (0.28, 0.30, 0.91), so its direction was nearly parallel to both wall faces: every cliff
   got zero Lambert and ~50 % of every frame was undifferentiated black mud.
2. **The dust-chase sign was inverted.** `rearGap += (1-pace)*…` meant SPRINTING pulled the
   dust onto you and braking saved you. The one key the game tells you to hold was quietly
   killing you — this is exactly the "bot dies at 110 m" that round 5 flagged and blamed on
   density.
3. **The slide made the player disappear.** The body rotated 66 deg nose-down, so from behind
   the camera you saw one brown hat brim and empty deck while ducking under a pipe.
4. **Jumps had no weight.** The camera followed P.y almost 1:1, so a jump read as a slight
   zoom; no ground reaction, no landing punch, no reward for air time.
5. **The camera lagged and sat too far back.** A 0.09 s z time constant left the lens 2.5 m
   behind at speed and the look-ahead was short, so obstacles arrived late.
6. **Sky had magenta smears.** `Math.pow(1-h*4.2, 3)` goes negative above h = 0.24 and a
   negative lerp factor extrapolates outside the colour gamut.
7. **The first ten seconds were an empty runway.** Hazards only started on car 3 and the
   generator is random, so every level opened with 45 m of nothing.
8. **Score pop-ups printed on the sky.** They projected a point 2.6 m from the lens and 2-4 m
   up, so "+120" landed on the far cliff, and they collided with each other.
9. **The HUD did not answer "am I doing well?".** Empty star pips were near-black on brown,
   and the only progress read-out was a cryptic 11 px "1024 TO ★1".
10. **The win panel awarded stars before the finish bonus**, so a run that had already beaten
    all three gates could be shown zero stars — while the same panel said "beat 3226 for
    three stars". Menu key-art also put the rider clipped behind the MENU button.

### What changed
- **Canyon relit.** Sun swung across the gorge to (0.70, 0.34, 0.63): one wall takes a hard
  warm key, the other falls into cool shadow, and the sky's baked glow moves with it. The
  wall vertex colour is now a compressed range around a bright mean (`(0.60+tone*0.32) * …`)
  instead of a three-way product that bottomed out at 0.20, and a new cool `fill` aimed from
  the shaded side keeps the dark cliff readable. Free asymmetry on top of the fix.
- **Dust chase corrected** to `(pace-1)*sp*0.62 - 0.34*dt`: sprint opens the gap fast,
  braking lets it eat you, and the constant drain means you can never coast forever. Hurt
  now costs 7 m with an 11 m floor instead of dropping straight to 4.
- **Slide rebuilt** as a readable baseball slide — hips low, torso leaned *back*, legs thrown
  forward, trailing arm out, coat skirt and bandana tail kick. He is legible from every angle.
- **Camera rig rewritten**: short fixed tracking (0.045 s z, 0.05 s x/y instead of 0.09/0.13),
  4.85 m back growing slightly with speed, drops 0.4 m while sliding, and follows the jump only
  halfway so the rider rises out of the deck plane. Look-ahead pushed to P.z + 13.5.
- **Jump / landing juice**: a pooled `ring()` impact system (10 instances) now fires on jump,
  landing, stomp, punch, every hurt and every explosion, plus a dust+spark ground burst,
  a 22 ms hit-stop and shake on landing, and a **BIG AIR +60** bonus for hops over 0.42 s.
- **Sky gamut bug fixed** with a clamped horizon-band factor.
- **Scripted opening**: cars 2-5 always run hurdle → stack → hurdle so every level teaches
  jump / dodge / jump in the first ten seconds before the random generator takes over.
  Run 1 shortened to 520 m at 18.5 m/s with a bandit, and runs 1-2 got a bandit each.
- **Oil slick reworked**: irregular wet stain with drips and a faint petrol sheen instead of a
  black disc under an additive teal ring (it read as a hole in the deck).
- **HUD**: empty star pips lightened and scale up when earned, a new score→next-gate bar, and
  a boxed plain-English goal ("★2 needs 662 more"). Dust veil toned down so a closing cloud
  alarms without washing the whole frame to orange. Pop-ups cleared when the run ends.
- **Pop-ups re-anchored** to just above the rider's hat in a 3-slot stack, clamped to the
  middle band of the screen.
- **Menu / panel key-art** reframed so the rider is clear of the buttons; exposure raised.
- **Win panel**: bonus applied *before* the star gates are read, and earned stars pop in with
  a staggered animation. Empty stars lightened.
- **Speed lines** spawned further out and dimmer — they used to scratch across the rider.

### Verified with shot.mjs
Zero console errors on the menu, level select, `#all`, runs 1 / 5 / 9 / 10, both end panels,
and 8 s holds of W. An 8 s sprint on run 1 now reaches 190 m and the loot quota with one heart
lost (was: dead by 129 m).

### Still weak (round 7 starts here)
- **Nobody has played this with a human hand yet.** The opening script and the star curve are
  still arithmetic, and I have only ever tested with a bot that never dodges.
- **The steam vent still has never been confirmed on screen** (run 5+ only).
- **The canyon is still two mirrored ribbons** — the *lighting* is asymmetric now but the
  silhouette is not. No drop-off side, no widening, no named set pieces or boss car.
- **No touch or gamepad input.**
- **The sharpshooter has no off-screen warning** and can still be cheesed by standing still.
- **Character animation is still minimal**: a leg sine plus the new slide pose. No lean into
  the strafe, no punch keyframe, no coat physics.
- **The grade pass still warms the highlights**, so the cool wall tints come out slightly
  muddy violet rather than slate.
- **Endless mode is thin** — the same generator plus a speed ramp, no waves or modifiers.
- **The level-select grid overflows** at 1280x720 (row 3 tips are clipped) and the four-digit
  star thresholds on the cards read as arbitrary.
