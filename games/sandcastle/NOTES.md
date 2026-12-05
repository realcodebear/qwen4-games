# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. Crabs, hermit crabs, gulls, armoured **shellbacks** and
tunnelling **sandworms** burst from burrows and march on your sandcastle; you place sand walls,
bucket cannons (water drops), beachball mortars (AoE), shade parasols (slow), **sun ray lenses**
(continuous armour-piercing beam) and **crab traps** (ground snares) to stop them.
Fixed self-framing orbit camera over a fully 3D island.

- Hook (10 s): the burrows **rumble and spit sand the moment the beach loads**, a build countdown
  runs, and you can call the wave early for bonus shells. INCOMING previews the next wave.
- Core loop: **12 beaches**, 3-6 waves each, shell economy, 3 tower upgrades, 1-3 stars by castle HP.
- Debug hashes: `#all` unlock, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, place, give, spawn, skip, win, lose, state, towers, foes, beam, proj, fitdbg, setel).

## Rounds before marathon-sandcastle-R06
- **R00** built the game (3 towers, 4 enemies, wall-blocking AI, predictive lobs, pooled
  particles/chunks/rings/floats, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop).
- **R01** bugs + feel: camera rig, sticky build selection, tower select/upgrade/sell/pause/2x,
  ghost footprint + range + keep-out, HP bars, occlusion markers, bigger models, sky dome.
- **R02** art direction: shader ocean, sand + bump map, warm sun + PMREM env, ACES, rebuilt
  castle/palms/burrows, signboard HUD.
- **R03** content: shellback + sandworm; sun ray beam + crab trap; beaches 9-12.
- **R04** fun/depth: tower unlock curve, score + medals + GOLD badge, mission strip, ambience bed.
- **R05** replaced the pancake island with one real terrain mesh, rewrote the sea depth ramp,
  rebuilt the end screens and menu scrims, scaled enemies up 35 %, re-weighted the score,
  retuned beach 1, added the INCOMING chip.

## Round 6 (this round) — bugs, camera, framing, game feel
### The 10 worst problems I saw in shot.mjs screenshots
1. **No sky and no horizon anywhere.** At el=.80 the top of the frame is 23° below the horizontal,
   so the sky dome was never visible: every frame was a flat disc floating in a blue void.
2. **The camera was 2x too far away.** `fitDistance` fitted the *whole* island circle with a
   6 % side margin, so the island used only ~45 % of the frame width and towers/crabs were tiny.
3. **Enemies dragged the camera in and out.** Live enemies were added to the fit points, so the
   camera pumped continuously during every wave — the single most janky thing in the game.
4. **The sea had ugly white radial streaks.** The swell used polar noise (`fbm(vec2(ang*2.6, d*.10))`)
   which produces long scratches radiating out of the island. It looked like scored glass.
5. **The Sand Wall was a pale grey bread-loaf.** A rounded box plus three domes read as a baguette
   (and after one attempt at sandbags, as a wooden bench with lumps under it). It never read as a wall.
6. **The Sun Ray beam was an opaque white plank.** A flat additive cylinder at .5-.9 opacity with a
   white core looked like plastic, not light.
7. **Placement feedback was invisible.** The range ring was a 1 px hairline, the ghost was cloned and
   tinted 100 % green so it read as a slime blob, and the keep-out ring was a barely-there cream line.
8. **The bottom-centre of the screen was dead space owned by the HUD.** INCOMING + "Wave in Ns /
   Call now" sat right where the near build ring is, so towers placed there were invisible.
9. **The title screen showed nothing.** The castle sat exactly behind the title, the island was a
   dull grey-olive disc, and the keys line was unreadable.
10. **The win/lose card still hid the island**, and the win celebration was a single 1.5 s burst that
    was always over before you looked at the screen.

### What changed
- **Camera rewritten.** Fit now uses an *ellipse* (sides at r=15.3, near shore 13.2, far shore 9.6)
  with the near/far shore allowed to crop under the UI; **enemies are out of the fit entirely**;
  elevation dropped .80 -> .645; focus drift cut from .45/3.6 to .30/2.2 and slowed; the level-start
  intro punch reduced from 1.5x to 1.28x. The island now fills ~80 % of the frame width and the
  camera no longer pulses during waves.
- **New `setLift(px)` view offset.** The projection is nudged per state: +52 in play (the whole
  island rides above the build bar), -16 in the menu and -72 on the end card (the island drops
  under the panel). This is what finally stopped the near build ring hiding behind the HUD.
- **Sea shader rewritten again.** Swell is now planar crests bent by *world-space* fbm (no more
  radial scratches), the depth ramp is re-tuned for the new closer camera, sparkles were added to
  the open water, the glitter path is wider, and the haze band moved to d=34..125 so the water
  meets a bright horizon instead of running off to a flat fill.
- **Distant islets.** Two rings of low hazy land (8 near islets at r≈100-140, 9 far humps at
  r≈110-155) now sit in the band that is actually on screen, giving the ocean a horizon.
- **Sand warm-up.** `envMapIntensity` .26 -> .06, hemisphere ground colour warmed, and a second
  warm bounce light added from the far side. The grey-olive cast at low camera angles is gone.
- **Sand Wall rebuilt as a stacked sand-block rampart**: packed footings, two chunky courses and
  three merlons, shells pressed into the face, a drift of spilled sand. Readable at every angle.
- **Sun Ray beam is now a shader.** Rim-lit tube (`pow(1-|N.V|,1.5)`) with travelling hot bands,
  a separate white core, an additive focal sprite inside the lens, and a bigger impact flare.
- **Placement feedback**: range ring is now a 3-layer thick/bright rim, the ghost is only tinted
  55 % toward the signal colour (stored as `material.__base`) so you still recognise the tower,
  the footprint disc pulses harder, keep-out opacity .32 -> .55.
- **HUD decluttered**: INCOMING moved to the top-left under the mission chips, "Wave in Ns /
  Call now" to the bottom-left. The bottom centre is now only the build bar.
- **Title screen rebuilt**: content is top-aligned, the menu scrim is a vertical gradient with a
  2 px blur, and the menu camera frames the castle in the lower two thirds. It finally shows the game.
- **End screens**: the island now sits in the lower half with the castle visible behind the buttons,
  and the win celebration **loops** while the panel is up instead of firing once.
- **First-10-seconds hook**: every burrow shakes, bursts sand and emits a ring the instant a beach
  loads, plus a small camera shake.
- Fixed: the hint said "press 1-4" (there are 6 towers); `DBG.beam()` updated for the new shader.

### Still weak (honest list for round 7)
- **The island silhouette is still a smooth circle.** The dune ridge is an analytic ring; two or
  three real noise blobs plus a wobbly shoreline radius would do more for the "island" read than
  anything else left. Nobody has done it in three rounds.
- **Draw calls are still high**: ~530 on beach 9 and ~590 on beach 12 with 9 enemies. The static
  crab/gull/shellback sub-meshes are still separate; merging each enemy into one baked mesh is the
  top perf task and is still undone.
- **The parasol canopy is huge at the near camera** (canopy r=1.5 x BSCALE 1.3) and blocks a third
  of the island when placed on the near shore. Needs a smaller canopy or a "see-through when it
  occludes your selection" rule.
- **No wave-intensity audio, no boss sting, no duck on pause** — the ambience is still one loop.
- **Crab models are still basic** (sphere body, torus legs, googly eyes). They read fine now at the
  closer camera but the shellback's armour and the worm's segments are the two that look cheapest.
- **The mortar's tube reads as a dunce cap** and the sun lens as a gold hoop from some angles;
  both need one more pass on silhouette.
- **Balance of beaches 9-12 is still untested at real time** (headless runs at ~50 % clock).
- **The trap still has no visible reload** and the worm has no sand telegraph other than particles.
- **Menu/end camera lifts are hand-tuned magic numbers** (-96 / -72); they will break on very tall
  or very short viewports because `setLift` is in pixels, not a fraction of height.
