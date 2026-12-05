# Sheepdog Round-Up - round notes

## Old rounds (summarised)
- **R1/R2**: voxel meadow, flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - R7**: 13 levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R8 - R12**: the bull, golden fleece, the gale, levels 11-13, the ground
  detail FRAGMENT SHADER, `camClear()`, prize-ewe rosette, tree band.
- **R13/R14**: the magpie (steal minigame), THE RALLY, levels 14-16, dog coat pass.
- **R15 - R18**: playthrough polish, THREE-QUARTER chase rig, one-press-to-play,
  THE CALL, minimap wedge, level-select tags, VISUAL PASS, THE CREEK.
- **R19 - R22**: gate waypoint, per-sheep identity, DOG COATS, HURRY, the gold
  CALL, rebuilt level select, light rig de-blued, screen-constant pops, crowd
  rig, the gateway is not blockable, gauges as recessed tracks, trees with
  tapering trunks, no ground marker under the dog.
- **R23**: THE FOX + its den, hay bales + trough as solid props, sprint made a
  resource, the 8x3 level grid.
- **R24**: BONUS GOALS, flock tonal variety, bark juice, mid-paddock cleared,
  the mill rebuilt, HUD collisions, dog lifted for dusk.
- **R25**: the dog rebuilt on collie proportions with a real gait; the canopy
  occlusion test made 3D; the chain bar became a countdown; a fence-pin
  watchdog. Round 1 went from 0 penned in 50 s to a 27 s win on the autopilot.
- **R26** (focus: bugs / controls / camera / feel): sprint is a 6 s tool again,
  the dog went black-and-white with a cream dorsal stripe and now TRACKS the
  nearest loose ewe, the chase rig became a character rig (9.5 m / 7.5 m / 50 deg),
  an unconditional 11 m leash stopped the one-ewe-that-ate-the-round, the dog
  can no longer bulldoze a chased ewe, the bark reacts on the frame it is
  pressed, the sward greens were lifted so white wool stops camouflaging, the
  level-select hazard chips stopped breaking words, sheep no longer park on the
  dog's nose.

## Round 27 (this round) - focus: VISUAL QUALITY / ART DIRECTION
Shot log: title, level select, brief, first seconds, jog, sprint + bark, a
free-cam close-up of the dog (twice - one landed inside a tree), a forced fail,
level 22 (night) before and after the coat fix, and a 22-level load loop.
**Zero console errors in every pass** (one GLSL syntax error - the word `struct`
- was caught and fixed immediately).

### The 10 worst things I saw this round
1. **The light was a noon lamp.** Every sun was 45-60 degrees up, so every shadow
   was a small dark puddle under the object casting it. Trees, fences, the mill
   and the dog threw nothing across the field: the meadow was lit from directly
   above and read as flat artwork, not a place.
2. **The ground was one value everywhere.** ~76 m of evenly lit green with noise
   on it. No structure at the scale the chase camera actually sees, so the bottom
   half of every frame is empty paint.
3. **No aerial perspective.** Fog started at 105 m - past the far fence, past the
   tree line, past everything that matters - so the paddock, the trees and the
   hills were three flat cut-out bands stacked on the horizon.
4. **The dog had no head-to-body break.** From the only camera that matters the
   animal is a black barrel with a small knob on the end: the cream ruff sat
   under the shoulder line where the camera cannot see it.
5. **The tail still read as a separate object** (open since R24): the plume left
   the hip at 46 degrees and went straight, so from behind it projected as a
   white plank lying across the rump.
6. **The bark gauge was from another game.** The only cold object in a warm
   brown/gold HUD - a pale blue slab - and it stayed pale blue while recharging.
7. **The minimap was the least legible instrument on the HUD**: a near-black
   green disc with 7%-alpha grid lines, in the one corner players look at.
8. **Night turned the player into a grey ghost.** The R26 ink coat got a COOL
   emissive lift plus a 0x8e9cc4 fill at 0.46, so on level 22 the dog rendered as
   a pale blue slab - the exact opposite of the black-and-white fix.
9. **The scene had no warm/cool temperature range**: everything sat in the same
   yellow-green, so nothing separated from anything else.
10. **Level-select cards are still 21 grey locked tiles** and read as a disabled
    form rather than a reward map (carried, not fixed this round).

### What changed
- **THE SUN IS AN AFTERNOON SUN NOW (1, 9).** Noon 54/66/30 -> 66/46/38, morning
  -> -72/38/46, golden -> 70/24/50: 30-35 degrees of elevation instead of 55-60.
  Sun intensity up (3.05 -> 3.30) and the sky bounce down (0.60 -> 0.50) so the
  long shadows are shade, not black holes. The shadow box went 34 -> 48 m so the
  longer shadows are not clipped, the bias was retuned for the lower angle and a
  1.5 px soft radius was added. Trees, fence rails and the dog now lay shadows
  ACROSS the paddock - this is the single biggest change of the round.
- **THE GROUND HAS STRUCTURE (2).** Two low-frequency mown bands at different
  angles, wobbled by fbm so they never read as a barcode, are added in the ground
  fragment shader: +/-7% value plus a warm straw shift in the short grass. The
  field is now sunlit crowns and shaded lanes at the exact scale the camera sees.
- **AIR (3).** Fog pulled from 105/360 to 62/285 (noon), 66/300 (morning),
  58/275 (golden) and the fog colours lightened towards the horizon, so the far
  half of the field, the tree line and the hills sit in real atmosphere.
- **THE DOG HAS A NECK (4).** The cream ruff is wider (0.58 -> 0.70), taller and
  sits ABOVE the shoulder line with nine puffs instead of seven, so from the
  chase camera there is a cream band between the head and the barrel.
- **THE TAIL IS ONE CURVE (5).** The plume now leaves the hip lying ALONG the
  topline (0.24 rad) with a thicker ink root, then climbs at 0.86 - the root is
  hidden by the rump cap and the brush reads as a single scimitar.
- **THE HUD IS ONE PALETTE (6, 7).** The bark gauge is meadow leaf-green and goes
  slate while it recharges; the minimap disc is a lit pasture (sunlit centre to
  shaded rim) with a brighter survey grid.
- **NIGHT IS NIGHT AGAIN (8).** The ink and soot coats get a small WARM lift
  instead of a cool one, and the night fill / hemi were cut (0.46 -> 0.34 / 0.70
  -> 0.62). The dog is a dark animal with cream marks at dusk and midnight.

### Still weak (honest list for round 28)
- **The materials are all flat Lambert.** Every face of the dog, the sheep and
  the props is one flat colour; there is no specular, no gradient across a body,
  no rim. A cheap vertex-gradient or a hemi-driven top-light term on the
  characters would do more than anything else left on the render side.
- **Grass tufts still read as litter close up.** At 2-3 m the blades are visible
  as pale green shards on the sward. They need to be shorter and closer in value
  to the ground, or faded out by camera distance.
- **The mid-frame is still empty.** The chase rig is good but there is nothing in
  the lower third of the frame but grass: no trodden lanes, no flowers near the
  working area, no foreground props.
- **The fleece is still a gold box** with a glow ring; it should be an actual
  fleece (clumped wool, hanging skirt, sparkle).
- **The windmill is still clipped** by the top of the frame on some levels.
- **The straw apron still spills** outside the pen with a hard polygon edge.
- **Level select**: 21 grey locked tiles dominate; the cards should show a
  silhouette / teaser for locked rounds instead of a disabled grey box.
- **The endgame and hazard grace periods from R26 are untouched** - the last two
  sheep still take 40 s and threats still fire early on level 13.
- **No flock queue behaviour** at the gateway.
- **Bonus goals are still not tuned per level.**
