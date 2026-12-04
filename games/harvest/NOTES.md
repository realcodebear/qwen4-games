# Harvest Day - round notes

R1 start screen, fences, collisions, mud, wheat rebuild, grain economy, barn
guidance, minimap, day timer + ranks, driving feel, audio, camera re-tune.
R2 (kept): full art pass - ACES + bloom, brighter wheat, stubble, steep 3/4
chase cam + sight-line guard, new skies, mountains/clouds/trees/pond/windmill/
yard props, glassmorphism HUD. R3/R4 (kept): 10-level campaign with shapes,
stars, skins, localStorage, golden sheaves, chain multiplier, popups, load
count, per-level goals and clocks. R5 (kept): slim wheat stalks, plots enlarged
to fill the yard, sky/fog matched, neighbouring farms + hedgerows.
R6 (kept): camera rebuilt for sky-in-frame + feel, wheat tuft v2, own stubble
mesh, fog/horizon retune, smaller dust, steering authority, guidance at 45%.

## Round 7 (this round) - focus: visual quality / art direction
Playtested with 16 screenshots: menu, first seconds, driving, turning, day,
sunset, overview, cinematic, win panel, dust/straw close-ups.

### The 10 worst problems at the start of the round
1. **Everything was paper.** Every material was MeshLambert - no specular
   anywhere, so the combine, silo, glass and paint all read as flat card.
2. **The lighting was flat and washed out.** sun 2.0 + hemi 0.55 + a strong
   ambient pushed the crop and the soil through ACES into white; nothing had
   a bright side and a dark side.
3. **Shadows were mush.** `normalBias 0.6` on a 300-unit shadow frustum meant
   the combine barely cast a contact shadow, and the map was static at the
   world centre so detail far from it was blurry or missing.
4. **The dust puffs were literal cubes** - 0.4-unit opaque-ish boxes at 30%
   opacity, up to 0.9 units, which read as white rubble tumbling behind the
   machine. The straw "particles" were the same cubes, only brown.
5. **The crop could not close over the soil.** Seven thin stems per 2-unit
   cell left the bed showing everywhere, so the field looked like a carrot
   field of scattered sprouts rather than a wheat canopy.
6. **The soil was dark chocolate** and the cut swath was indistinguishable
   from unploughed ground; the stubble was too short to read.
7. **The horizon was three problems at once**: white paper-cone mountains at
   r 470 close enough to be in the shot, a milk-white fog band starting at
   150 units, and neighbouring farm patches that from the overview camera were
   flat untextured tan trapezoids floating in the grass.
8. **The combine disappeared into the crop.** The header was the same red as
   the body trim, the rear grille caught the blue fill light and turned cyan,
   and the camera sat low enough that the wheat hid the whole machine.
9. **The HUD was a debug panel**: 25px title, four equal-weight 14px bars, a
   1.5px grey border, and a minimap that was one flat beige square.
10. **Sunset was a pink fog bath** - a low sun pointing away from the camera,
    a pink hemi dome and no fill, so every unlit face (including the barn
    roof) went to black.

### What changed
- **Materials**: `M()` is now MeshPhong (shininess + a dark specular) for every
  prop and the machine; a new `ML()` (Lambert) is used only for the ground and
  the instanced crop where the specular costs frames and adds nothing.
- **Light rig**: sun 1.85 with a 190-unit shadow box that **rides with the
  harvester** every frame (crisp contact shadows everywhere), `normalBias`
  0.6 -> 0.32, a new cool `fill` directional from the opposite side, hemi
  rebalanced, exposure 1.18 -> 0.96, and the sun disc narrowed so bloom stops
  blowing a white hole in the sky.
- **Wheat rebuilt as a real tuft**: new `mergeBlades()` builds each blade with
  its pivot at the soil, leans it and yaws it, and bakes a two-tone gradient
  (dark root -> bright tip, cooler stem / warmer ear) into the vertex colours,
  so the canopy fakes its own occlusion. 9 stems + 5 leaves + 5 ears per plant,
  instance scale pushed to 1.8-2.35 so the canopy closes, hue pushed to a
  warmer gold, and only the ears cast shadow (the stems were 20 fps of
  invisible shadow work).
- **Particles rewritten**: straw is now a 0.62 x 0.1 sliver that tumbles, grain
  a small kernel, and dust is a new **GL-point sprite pool** (`makeDustPool`,
  one draw call, soft radial falloff in the fragment shader, per-particle size,
  alpha and colour, dust grows and drifts as it fades) - no cubes anywhere.
- **Soil**: new tilled texture - lit ridge crests, shaded troughs, straw
  flecks and sun-bleached drifts - plus taller, paler stubble so the cut swath
  reads immediately.
- **Horizon**: mountains pushed to r 640-900 and tinted blue-grey, fog pushed
  to 250/780 (day) and 240/780 (sunset) so they melt into haze, and the
  neighbouring farm patches got a crop-row texture + a softer headland strip.
- **Combine**: deep-green body with real specular, cream cab, **amber cutter
  bar** with a dark knife rail under it, non-cyan grille.
- **Camera**: 15.6 high / 21.5 back / look 3.8 - the machine clears the crop
  but the header, the swath and a band of sky are all still in frame.
- **Sunset**: warm low sun (2.75) from higher up so it rakes across the crop,
  purple-violet fill, warmer hemi, exposure 1.0 - golden hour instead of pink
  fog.
- **HUD**: tighter panel (21px title, 12.5px rows, 10px bars), a gold hairline
  under the title, a bigger tabular clock, warmer borders, and a minimap with
  darker grass, a grid, brighter standing wheat and a darker cut colour.
- Popups got a 4-way dark outline so they stay readable over bright wheat.

### Still weak (start the next round here)
- **The tuft still reads as a spiky shrub up close** (like a small palm). A
  crossed-plane canopy with a wind shader, or 3D-angled blade quads, is the
  honest fix; the box version has now given what it can.
- **Cut ground is a flat brown plane.** A windrow ridge of straw piled along
  each pass, and tyre tracks in the soil, would sell the harvest far better
  than the current stubble alone.
- **The combine is still a green box from behind.** The cab, the auger and the
  grain tank are the story and none of them read at chase distance; it needs a
  silhouette pass (tapered body, visible auger, darker glass).
- **Dust is now subtle but so subtle it barely exists** at 0.105 alpha; it
  wants a warmer tan colour and a few big slow puffs on impacts instead.
- **No level-start beat**: the machine just appears in the field.
- The overview camera still shows the farm as a flat toy map; it could use a
  slow drift and a vignette to feel intentional.
- `window.__h` debug hook is still in the file.
- Sound mix is still unverifiable headless.
