# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Ride the face (A/D carve, W pump, S stall/duck),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden shells,
skim hazards for CLOSE CALLS that fill a FEVER meter, ride SET WAVE windows for x2.
9 beaches + an endless Score Attack, 1-3 stars, boards + wetsuits unlock, localStorage saves.
`#all` unlocks everything. `#auto` autoplays beach 1 (attract / scoring test).

## Rounds 1-6 (summary)
- **R1** killed the dead attract mode, rebuilt the chase rig, added sets & lulls, fixed the dead
  Space launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2** art direction: ripple normals, form shading, low side sun, procedural sand, softer swell.
- **R3** camera re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack; beaches 8-9.
- **R4** CLOSE CALLS + FEVER meter. Wave/curl rebuilt so the camera is never inside it. Shells
  rebuilt as scallops. HUD contrast. In-run difficulty ramp. Audio bed + event stings.
- **R5** palette + light rebuild, camera made rider-relative, crest made a solid white lip,
  bloom tamed, foam churn, offshore whitewater, saturated sky, sun raised, HUD overlap fixed.
- **R6** LOW BOARD CAM (rider-relative, ~2.5 m under the crest), sets that peel 0.26→1.12, sky +
  fog de-washed, water re-textured (cross-line chop, lip shadow, shed), crest spray x4, bigger
  aerials, near-lens cull, slate rocks, night foam glow, menu/results layout fixes.

## Round 7 (this round) — art direction pass: colour, light, sky, wake, camera, HUD
### The 10 worst problems I saw in shot.mjs frames
1. **The whole ocean was one milky cyan.** `uDeep` was 0x053f63 and `uMid` 0x0eb3c4, and the form
   term only multiplied to 0.44, so the trough and the face were nearly the same value. The frame
   had no dark anywhere — the strongest reason it read as "washed out placeholder".
2. **The wake was one giant white blob.** `updateTrail` never moved the 34 ribbon samples
   backward, so all of them stacked on top of the board: 34 alpha-blended quads = an opaque white
   smear filling the bottom of the frame. This was the single ugliest thing in the game.
3. **The wave did not tower.** Level wave heights were 9-14 m against a 19-25 m/s rider, so the
   lip sat on the horizon and the "wall" was a low hump. Nothing in the frame said "big wave".
4. **The clouds were flat white paste.** MeshLambert with `emissiveIntensity 0.95` blew them out
   to pure white, and at r=820-1500 with base 46-92 they were huge crumpled-paper blobs filling
   a third of the sky.
5. **The upper sky was dead.** Nothing between the cumulus and the top of the frame.
6. **Spray read as bokeh discs.** Hard round sprites, alpha 0.8, point size clamped at 110 px and
   no fade near the lens, so lip mist became opaque white circles floating in the air.
7. **Hazard glows flew through the lens.** The near-lens cull was a hardcoded `z < -4.5`, but the
   chase cam sits at z ≈ -7, so a shell's additive halo passed 2 m from the lens and filled the
   corner with a rainbow-fringed blob (visible in three consecutive frames).
8. **No contact shadow.** The rider and board floated; the water shader takes no shadows and the
   existing contact shadow was 0.55-alpha and barely visible.
9. **No speed cue in the render.** No motion blur, no radial streaks, no lens response to speed —
   the first 10 s felt like a slideshow of a static shot.
10. **Menu bugs.** `renderMenu()` appended a fresh "Kit" label + cells every time without clearing,
    so the panel grew a duplicate KIT row; and `.lbl` is cyan (#7fe6ff) which is unreadable on the
    cream menu panel.

### What I changed
- **Ocean palette rebuilt for contrast.** `uDeep` 0x022c4e, `uMid` 0x0694ad, `uShallow` 0x63e0d4;
  the channel now mixes to `uDeep*0.55` by 360 m. Form term is `0.26 + 0.96*smoothstep(0,0.74,face)`
  so the trough is genuinely dark and the wall genuinely lit. Added `lam` — long diagonal laminar
  bands running down the face, the striation a real wave has.
- **All the "paint white on water" terms turned down** (lace 0.40→0.34 and now tints the water
  instead of mixing to white, `stri` 0.60→0.36, `cross` 0.34→0.20, `shed` 0.62→0.40) and the foam
  ramp darkened in the hollows. Fog pulled to 300/1700 so the far water meets the sky as haze.
  Offshore whitewater lines shortened and faded out by 340 m — no more horizon garbage.
- **The wake is fixed and re-designed.** `updateTrail(..., dz)` streams the ribbon backward through
  the world, so it is a real 12 m foam wake instead of a stack. New shader breaks it into churn
  with two noise octaves, tints it from pale blue to white, and drops the peak alpha to 0.30.
- **Waves are waves now**: every level's `wave` raised ~35% (beach 1 9.4→12.8 m … Cliff Break
  14→18.4 m). Combined with a taller, tighter camera rig the lip and the wall finally enter frame.
- **Camera re-tuned**: dist 7.2→6.3, height 1.9→2.25, look-ahead 20→19 m, fov 72→64, plus a
  speed "push" that drifts the rig back and opens the fov when you pump. The rider is ~2.2x larger
  in frame than in R6.
- **Clouds rewritten** as an instanced custom shader: cool blue belly → white body → sun-warm
  crown, three tone steps plus a sun-facing term. Cumulus layout (wide flat base, two towers),
  pushed out to r 1500-2600 so they are sky furniture, not foreground props.
- **Cirrus added**: 16 soft canvas-gradient streaks high in the sky at 0.10-0.20 opacity.
- **Spray re-made**: feathered `pow(smoothstep(...),1.7)` droplets, alpha 0.8→0.62, point size
  clamped 110→74 px, and a `smoothstep(1.2,5.5,-mvZ)` fade so nothing blooms into a disc at the lens.
- **Near-lens cull is camera-relative** (`z < camPos.z + 7.5`) instead of a magic constant.
- **Contact shadow** made 2.9x3.8, darker (0.78 core) and full opacity on the water; it shrinks and
  fades with air height so it doubles as the aerial height cue.
- **Grade pass upgraded**: 6-tap radial speed blur driven by real speed + fever + air (`uSpeed`),
  saturation 1.24→1.30, deeper cool shadows, and a soft S-curve that kills the haze.
- **Menu**: gear grid rebuilt from scratch each render (duplicate KIT row gone) and the labels are
  dark teal on the cream panel.

### Verified with shot.mjs
Menu (with and without `#all`), 12 s of autoplay, carve + aerial, a close-call run with combo x4
and fever, mid-run at 333 m. **Zero console errors** on every run.

### Still weak — start the next round here (be honest)
- **The face directly in front of the lens is still a big pale sheet.** The trough and the far
  channel are good now, but the 5-25 m band of water under the camera is a flat light-teal ramp
  with only faint chop. It needs real near-field structure: bigger swell lumps, a visible
  sun-glitter path, and the `shed` whitewater broken into distinct tongues.
- **The tube still has no geometry.** Barrel is still vignette + slow-mo + fov, not a curtain of
  water over the rider.
- **The rider is still a doll**: bolt upright, no crouch depth tied to carve, no board angle at
  speed, no squash-and-stretch on landing. The contact shadow helps but the pose does not sell it.
- **Cirrus is barely visible** at 0.10-0.20 opacity — either commit to it or drop it.
- **Rocks at 3-5 m are an ugly grey slab** in the corner of the frame. They need a foam collar and
  a silhouette that reads at that distance.
- **Shell halos still fringe** slightly (chromatic aberration on the additive sprite). Consider
  killing chroma on pickups or shrinking the halo.
- **Speed blur is subtle**; a pumped ride should visibly streak. `uSpeed` is tuned conservative.
- **Beach 1's first 10 s are still empty** (no hazard, no shell run until ~15 s).
- **Trick system is shallow** (no combo chain, no "you will land it" cue), **fever is untuned**,
  and **score targets still come from one autoplay run**.
- **The menu attract cam does not orbit the rider** and the backdrop is half open water.
