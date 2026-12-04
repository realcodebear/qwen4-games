# Sheepdog Round-Up - round notes

Round 1 (kept, `history/sheep_r01/index.html`): voxel meadow, block terrain,
12 flocking sheep, pen + open gate + race walls, bark/scatter, stamina, smooth
chase camera, Web Audio woof/baa/win, basic HUD. Round 1 wrote no notes; the
file it produced is the one round 2 started from.

## Round 2 (this round) - focus: visual quality & art direction
Playtested with shot.mjs + a puppeteer probe: menu, first seconds of play,
running, sprint, bark, flock close-up, gateway, inside the pen, forced win,
80 s auto-herd run. Zero console errors, ~57 fps in headless.

### The 10 worst problems found this round
1. **The camera could end up inside a hill.** The horizon cones were scaled by
   their *radius*, so band 3 (radius up to 300 at distance 280) swallowed the
   whole world: at some spots the entire frame was flat pale haze with the dog
   floating in a void. Worst bug in the game.
2. **The ground was a checkerboard of random blocks** - per-cell `Math.random()`
   lightness made dark blotches that read as mould, not meadow.
3. **Everything outside the fence was an empty green plane.** The meadow ended
   at the fence and the rest was bare terrain to the horizon.
4. **Grass and flowers read as confetti/static.** Bright thin pins everywhere at
   uniform density, plus saturated pink/orange/purple cubes sprinkled evenly.
5. **Sheep looked like grey rocks.** Dull grey-white wool, muddy faces, no
   fluff, no variation - at gameplay distance they were indistinguishable from
   the stones.
6. **Lighting was flat and washed out.** Lambert + no tone mapping, exposure
   too high, blue fill everywhere: one mid-green wash, almost no readable
   shadows, no sun, no sky (the "sky" band on screen was fog + grey hills).
7. **Fences and the pen ignored the terrain.** Rails were straight boxes at a
   fixed height so they floated/sank over the hills; the pen (the goal) was
   invisible from the field and had no landmark.
8. **The gateway was unreadable and then blown out.** A giant additive light
   beam + 2.1x beacon + bloom turned the gate into a white blob, and the PEN
   sign was mirrored when seen from behind.
9. **HUD was generic and debug-like.** Flat grey-blue panels, a redundant
   "SPACE = BARK" plate, split stamina label, no orientation aid at all.
10. **The world had no horizon and no destination**: no sky gradient, no hills,
    no clouds in frame, plain white start/end cards.

### What changed
- **Renderer**: ACES filmic tone mapping (exposure 0.99), MSAA HalfFloat
  composer target, RenderPass + UnrealBloomPass (0.34 / 0.7 / 0.9) + OutputPass.
  Sun 3.0 warm at ~50 deg elevation, hemi 0.55, cool fill 0.3, shadow bias
  retuned (normalBias 0.09) which also killed the acne "trench" lines.
- **Sky**: gradient shader dome (zenith 0x0f6ccc -> warm haze horizon), sun
  disc + two glow lobes, 22 chunky voxel clouds at 34-68 high, three bands of
  unfogged hill silhouettes - every band placed so `r - w > TERR`, with a
  comment saying why. Camera far 2000, dome radius 1100.
- **Ground**: coherent value-noise palette (dark/mid/light/dry grass + sun
  bleaching on high ground) instead of random cells, plus a dirt trail
  function that paints a trodden path from the flock to the gateway.
- **Vegetation**: tufts are now low blades tinted from the ground colour, in
  patchy clumps (fbm density gate) - 2600 inside, 6000 outside the fence;
  flowers only in 34 small patches with a restrained palette; far fewer rocks.
- **The farm**: 5 crop fields with ploughed rows and soil borders, ~200
  instanced woodland trees, haystacks, a winding dirt track, a red barn with a
  real gable roof, a windmill with turning blades, feed shed, troughs, barrels.
- **Fences**: rails are built per post-pair and follow the terrain height.
- **Goal**: gate posts + header beam + double-sided PEN board + pennants +
  floating golden beacon + subtle pulsing ground ring; the blow-out beam is gone.
- **Characters**: dog got a red collar with a gold tag, white blaze, shoulder
  patches, flapping ears, a proper raised tail and dust puffs; sheep got 12
  fluff bumps, woolly fringe, per-sheep tint/scale, hooves and alert ears.
- **Effects**: shock rings on bark, screen shake, hearts + BAA + gate ring on
  penning, a gold screen flash, dust pool (90 instanced), camera shake.
- **HUD**: glass panels, flock counter with 12 gold pills, timer, compass pill
  that turns gold near the gate, live camera-relative minimap canvas (fence,
  race walls, pen, gate, sheep, dog arrow), stamina + bark-cooldown bars, hint
  that fades after 7 s, vignette + warm grade overlay.
- **Cards**: parchment start/win cards with a sheep badge, keys row, wool
  bunting; HUD hides behind the menu and the win card.
- **Trees/shelter occlusion**: hysteresis (hide inside 18, show outside 21) so
  trunks and the shed no longer block the chase camera without flicker.

### Still weak (honest list for round 3)
- **Terrain stepping.** Blocks are quantised to 0.5, so the meadow still shows
  long terrace edges and self-shadow bands. It reads voxel-ish but not clean.
  A smooth-ish surface with voxel detailing would be better.
- **The sky is barely on screen.** The chase camera looks down ~25 deg, so we
  only ever see a sliver of it; the horizon band (fog + hills) does all the
  work and still looks a bit like grey cut-out triangles.
- **Palette is green-dominant.** Almost everything is a shade of green; the
  gold/brown accents only appear near the pen and the crop fields.
- **Sheep silhouettes are still lumpy** from behind - the fluff bumps merge into
  one blob and the flock reads as a white mass at distance.
- **No wind/animation in the world** except clouds and the windmill: grass,
  trees and crops are static, so the meadow feels frozen.
- **The auto-herd bot only penned 6 of 12 in 80 s** - the flock still scatters
  in a way that is hard to drive; gameplay tuning may want another pass.
- Bloom is global, so bright HUD-adjacent geometry (beacon) can still flare.
