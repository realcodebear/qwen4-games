# Hay Run - round notes

## Earlier rounds (summary)
**R1** start screen, analog steering wheel, stable suspension, solid colliders + spatial hash,
chase camera, delivery sequence + stars, engine audio, particles, milestone posts, first HUD.
**R2** art direction: ACES + bloom + grade, PMREM env, sky shader, hill rings, clouds, patchwork
ground, textured road, `groundH()`, wind-swayed crossed-quad grass, round bales, detailed
tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R3** camera framing, off-road rumble, load warnings + GRIP bar.
**R4** campaign: contracts (quota + clock + load), score/combo, stars + best score in localStorage,
level-select grid, golden prize bales, mud, logs, cattle + horn, clean-driving combo, hit-stop,
floating score, rain/fog/night looks, river valley + bridge, landmarks.
**R5** fixed the runaway score / invisible stars bug, rebuilt the night contract and the river,
pulled the camera back, re-textured bales/road/grass, wooden toast pill, menu fixes.
**R6** golden bales, camera re-framed, lit-tinted grass, distance score, new delivery crane camera,
fail-card time, clocks loosened, start swoop, load feedback.
**R7** art direction: lit grass, higher-contrast lighting, contact shadows, de-neonised ground,
wider tree palette, 3-depth horizon, unified HUD panel, soft night beam.
**R8** content: 4 new contracts (12 total / 36 stars), sheep flocks, oncoming lorries, jump
kickers with a real air state, ramp readability, bounce light + softer grade, 12-card menu.
**R9** FUN: checkpoint gates with a perfect line + streak multiplier, trees rebuilt as low-poly
canopies, canopy dissolve around the camera, S/A/B/C ranks, gates in the result card,
night headlight readability, speed lines + tyre screech.
**R10** camera pulled closer/lower, brighter night sun, softer grade, ramp + air polish.
**R11** game feel: handbrake became a real drift, steering retuned, verge assist, road widened,
physics retuned, camera re-framed, first gate at 40 m, skid marks, drift FX, gate HUD pill,
outlined score pops, shrub hedgerows, dropped-bale recovery banner.

## Round 12 - focus: VISUAL QUALITY AND ART DIRECTION

### The 10 worst problems, found by playing 14 screenshots
1. **The meadow was one sheet of neon felt.** A single lime `MEADOW 0x8bbd5c` + a chalky white
   speckle texture, tiled at 6 m, under a 3.0 sun and a 1.16 saturation grade. Every hectare was
   the same colour from the cab to the horizon, with no grain and no patchwork.
2. **The river was a strip of brushed aluminium.** A Lambert plane with a repeating blue gradient
   map and an emissive floor: flat, opaque, tiling clearly visible, and a hard rectangular edge
   where the sheet met the bank. The single most placeholder-looking thing in the game.
3. **There was no light shaping at all.** `hemi` at 0.8 plus a 0.52 fill meant every up-facing
   surface got the same wash as the sunlit ones. Combined with a flat grade the whole frame sat
   in the top two octaves - a washed photograph with no blacks.
4. **No atmospheric perspective.** Fog started at 170 m and ended at 820 m, so mid-distance trees
   were as saturated as foreground ones and the farm had no depth - it read as a tabletop.
5. **Every tree was the same green as the grass**, so foliage never separated from ground and the
   canopies read as blobs of the same colour sitting on the same colour.
6. **Crop fields were poured-on neon.** Candy-green `0x7ec452` crop rows at full brightness on top
   of an already bright sun: a green slab with a hard straight edge on the meadow.
7. **The checkpoint gate was a debug label.** A flat maroon box with a serif "CHECKPOINT" on it,
   and because the chase camera sits 22 m behind the rig, it swept straight across the lens and
   hid the entire load at every checkpoint.
8. **The HUD was grey stickers, not wood.** Near-black rectangles (`#2b1e10`) with no warm halo
   floating over a bright farm, plus a bare unstyled "sound on" tag in the corner.
9. **Tree shadows were oil stains.** Long, near-black, smooth-edged smears on the grass once the
   ambient was low - they read as spills, not shadows.
10. **Night was black.** (Found after the first fixes: the new S-curve crushed both night contracts
    to near-black. Fixed in the same round - see below.)

### What changed
- **Ground palette rebuilt** to post-tonemap pasture tones (sage `0x83b25c`, olive, dry straw,
  warm plough soil) and **three octaves of drift** (very slow field-scale patchwork + a mid one +
  a fine one) in hue, saturation and value, so the meadow reads as mown turf in patches.
- **Ground texture rewritten**: the near-white speckle (55% of it) became warm straw and mid greens,
  more blade flicks, and the tiling halved (240x300 -> 118x148) so the grain is finally visible
  from the cab instead of landing inside a few centimetres.
- **River is now a real shader** (`MAT.water`, a ShaderMaterial with fog chunks): two scrolling
  ripple fields perturb the normal, a Fresnel term reflects the sky colour, a 110-power specular
  catches the sun, the middle is deeper than the shore, a sparkle term, and the sheet fades to
  foam at the waterline so the rectangle edge can never show. It answers to `applyLevelLook`
  (sky tint, night, rain) instead of being one frozen blue.
- **Lighting rebalanced**: hemi cut to 0.52 with a warm dirt-bounce ground colour, sun warmed to
  `0xffeec4` at 3.1, so the sun carves form again.
- **Grade rewritten**: real S-curve, but **midtone-only** (`mix` by a luminance smoothstep) so the
  shadows are not crushed; saturation down 1.16 -> 1.06; stronger cool-shadow / warm-highlight
  split; vignette 0.44 -> 0.40.
- **Depth**: fog pulled to 105-620 m with a cooler haze and the sky top deepened, so the middle
  distance now recedes and the horizon has air.
- **Grass / flower / hedge / crop tones** all pulled back towards the new palette; crop rows
  multiplied by 0.78 and field soil darkened, so a field reads as part of the landscape.
- **Gate banner rebuilt**: sawn oak plank with bezier grain, knots, shadowed rails, gold rules,
  bolt heads and a stencilled gate number, plus bunting pennants under the plank. Each gate has
  its own material and **fades out over the 15 m the camera crosses it**, so the load is never
  hidden by the arch you just drove through.
- **HUD**: `.wood` warmed and lifted with a brass hairline and a soft warm halo; the mute button
  is now the same oak with a speaker glyph instead of a grey tag.
- **Night lifted** after the regression: hemi x1.6, exposure x1.4, moon floored at 1.5.
- Verified: zero console errors on contracts 1, 7 and 8; 60 fps in headless throughout; the menu,
  a full autopilot lap, the barn approach and both night contracts all screenshotted.

### Still weak (start the next round here)
- **The near-field grass is still flat.** The ground texture is better but there is no blade
  geometry off the verge, so the meadow 10-40 m either side of the lane is a printed surface.
  Scattering grass clumps over a radius around the rig (pooled, ~2k instances) is the obvious win.
- **Tree shadows still read as smears.** They are long, soft and detached-looking. A tighter
  shadow camera around the rig, or fake per-tree blob shadows scaled to the canopy, would help.
- **The sky is unchanged and is now the weakest layer**: a flat pale wash with chunky low clouds.
  It needs a proper gradient, a visible sun, a warmer horizon band and higher, thinner clouds.
- **Fields have hard straight edges** where the crop slab meets the meadow. The hedges help but
  the corner joints are visible and the soil plane pokes out.
- **The perfect-line patch is still low contrast** against the dirt at 60 m (carried from R11).
- **Still one route** and **still one mode** (carried from R11) - twelve contracts on the same
  866 m. A second track or a gauntlet lap is still the biggest gameplay gap.
- **Night is better but not good**: the lit prop by the road edge still blows out to a white box,
  and a green field patch sits daylight-bright against a navy farm.
- **The trailer is still not pulled back by the verge assist** (carried from R11).
- **Sound has never been heard by a human.**
- **Perf is only verified in headless.**
