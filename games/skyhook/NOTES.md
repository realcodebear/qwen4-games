# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating islands to the golden beacon before the countdown dies; grab orbs,
build PERFECT chains and beat par for 3 stars. WASD move, SPACE jump, Q/E turn camera,
P pause, M music. **10 skies** (each with its own palette) + an **ENDLESS "SKY RUN"**.

## Round history (compressed)
- **R0–R2**: 6 levels → pendulum rope → star saves / level select → art direction pass
  (key light, bloom + ACES, rebuilt islands, shrine beacon, cable rope).
- **R3**: content — launch pads, storm wisps, updrafts, drifting isles, ENDLESS mode.
- **R4**: 10 sky palettes, camera rewrite, score/flow systems, web-audio music, wisp ZAP.
- **R5**: playthrough-polish — the swing actually swings, sky/palette rewrite, landing
  prediction, correct PERFECT rule (bottom of the swing), rope visible, meta (suits/stars).
- **R6**: LOOK + LEVELS + CAMERA round — the black void got an atmosphere, levels went from
  6-second straight lines to 7–12-isle S-curved courses, the camera stopped whipping.
- **R7 (this round)**: **ART DIRECTION / LOOK round.** Everything that read as placeholder —
  the additive sun blob, the traffic-cone scenery, the flat green plate islands, the muddy
  single-tone haze, the chip-pile HUD — has been rebuilt.

## R7 — the 10 worst things I saw (playing it with shot.mjs, 15 screenshots)
1. **Every frame was one muddy tone.** Sky gradient had no structure, fog lifted everything
   to the same mauve/brown, and ACES turned dark linear values into pastel. No colour story.
2. **The sun was still a blown-white additive blob** (sprite + 52-unit halo) eating the left
   third of the frame and blooming over the HUD.
3. **Distant scenery was a row of literal traffic cones.** Stacked cylinders tapering to a
   point — the single most placeholder-looking thing on screen.
4. **The starting island was a giant flat pale-lime plate** filling the bottom 40% of the
   frame: perfect circle, no colour variation, no surface detail, no rim shading.
5. **Mid-distance was empty**, so the left/right thirds of every frame were bare sky.
6. **Trees were pale grey-green chess pawns** (a hard-coded `0x7fae52` highlight on every
   conifer regardless of the sky palette).
7. **HUD was a chip pile**: an unlabelled score box, two unlabelled bars (one invisible),
   and a floating "PAR 41 S" with no chip. Nothing aligned, no hierarchy.
8. **Stars were scattered down to the horizon** in bright skies — read as dust on the lens.
9. **Everything was uniformly lit** (hemi 0.95 + ambient 0.34 + fill 1.15): no rim light, no
   shadow contrast, islands looked like unglazed clay.
10. **No post grade at all** — bloom was the only effect, so the image had no vignette, no
    contrast curve and no cohesion between the bright sky and the dark rocks.

## R7 — what I changed
- **SKY SHADER REWRITE.** Real vertical gradient (deep zenith → cool mid → warm horizon wedge
  on the sun azimuth), a **cool counter-glow opposite the sun**, two layers of **procedural
  fbm cloud** (high cirrus + a low stratus bank hugging the horizon, tinted per sky), and a
  **cloud-sea floor below the horizon** so the drop you are falling toward is actually visible.
  Dither kept to kill banding.
- **SUN IS NOW DRAWN IN THE SKY SHADER** (tight disc + limb + halo + wide low bloom). The
  additive sprite and its 52-unit halo are gone. Sun moved to `(-0.46, 0.095, -0.88)` so it is
  an ahead-of-the-course backdrop the isles silhouette against, not a corner blob.
- **NEW GRADE PASS** (`ShaderPass` after `OutputPass`): saturation lift, warm-highlight /
  cool-shadow split tone, an S-curve for contrast, a vignette and faint grain. This is the
  single biggest "it finally looks like one image" change.
- **LIGHTING RIG REBUILT**: key 3.1→3.6 warm, ambient 0.34→0.16, hemi 0.95→0.52, fill 1.15→0.62
  cool, plus a new **warm back-rim from the visible sun direction**. Shadows now read.
- **DISTANT SCENERY REBUILT (again, properly)**: layered **mesa** silhouettes — domed top,
  two stepped rock shelves, a short blunt root and 1–3 skyline spires — 16 of them, each one
  tinted toward the sky haze by its distance so they read as atmospheric layers.
- **NEW MID-DISTANCE PARALLAX LAYER**: 14 squat floating mesas 38–118 m to either side of the
  course with trees/boulders on top, hazed 34–42 % toward the sky so they fill the empty
  thirds of the frame without competing with the real islands.
- **ISLANDS**: irregular coastline (the cap is now radially wobbled so it is not a perfect
  circle), patchy grass + sun-side/shade-side variation + **rim ambient occlusion**, 4× more
  grass tufts, extra boulders, and a **much deeper grass palette** (the old lime blew out to
  yellow under the key light).
- **CONIFERS** rebuilt: palette-driven, darker at the base and warmer at the tip instead of
  one hard-coded pale green.
- **CAMERA** pulled back/raised again (back 8.4→11.6, height 3.4→4.9, side 2.1→3.0, look-ahead
  6.5→8.5 and lowered) so the launch isle frames the shot instead of filling it.
- **HUD REDESIGN**: labelled `TIME` / `CROSSING` bars, `SCORE` inline label, PAR moved into a
  matching chip, tighter/darker chips, smaller type, consistent right-hand stack.
- **STARS** now only above y≈0.22.
- Fog pushed out (near 150 / far 900) so the near world stays crisp and the haze is reserved
  for real depth.

## Verified with shot.mjs (zero console errors in every run)
Start card, sky select, sky 1 launch + hooked + orb pickup + score, sky 10 (12 isles, 336 m),
menu camera with the new cloud sky.

## Still weak (honest — R8 starts here)
- **ENDLESS has no scenery at all.** The new far-isle + mid-parallax layers live inside
  `buildLevel`, and `startEndless` calls `clearWorld()` directly, so SKY RUN renders against
  empty sky. Factor the scenery into its own function and call it from both.
- **Distant isles still taper too much.** Better than cones, but the root is still long enough
  that at some angles they read as funnel shapes. They need a *flatter* keel and more variety
  (arches, broken shelves, a few huge background mountains).
- **Skies 1 and 4 are still brown/mauve monochrome.** The palettes themselves are muddy; only
  sky 10 (CYRN) and 3 (JADE) look genuinely good now. Each palette needs a hand-tuned pass
  with a real complementary split (warm sky / cool ground bounce).
- **The island bodies are still one flat strata wash** — no ledges, no overhangs, no vines or
  hanging roots, so the underside of an isle is the least interesting surface in the game.
- **No weather or motion in the sky**: the clouds drift but nothing reacts; no god rays from
  the sun, no light shafts through the isles.
- **The player is still small** at the new camera distance and has no silhouette read from
  behind (hood + cape are the same value as the sky).
- **Checkpoint flag is still a flat untextured plane**; the pads/wisps/updrafts were not
  touched this round and still look R3-era.
- **Sound is unchanged since R4** and there is still no audio feedback for the shockwave /
  landing punch / PERFECT chains.
- **Par times are still estimates** and the third star is probably too easy for a good player.
- **No touch controls**; aim assist is mouse-only.
- **The ZAP counterplay is still undiscoverable** — nothing in the HUD teaches it.
