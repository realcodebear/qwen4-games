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
**R5-R7** score/star bug fixed, camera pulled back and re-framed twice, art direction pass.
**R8-R9** content: 12 contracts / 36 stars, sheep flocks, oncoming lorries, jump kickers with a
real air state, 12-card menu; checkpoint gates with a perfect line + streak multiplier,
low-poly canopies with camera dissolve, S/A/B/C ranks, speed lines + skid marks.
**R10-R12** camera pulled closer/lower, game feel (handbrake became a real drift, steering
retuned, verge assist, road widened, skid marks, drift FX, gate HUD pill), art pass.
**R13** windfall bales, bulls, farm barriers, 4 new contracts (16 / 48 stars), 8 gates, fixed a
real `hide is not defined` crash, intro tips turned into a queue.
**R15** geometric gate fade, camera re-framed (boom 26.5 m), BACK ON THE LANE chevron, WINCH,
real pause, water shader fixed, sky haze/cirrus, ranks earned on the lane, tips re-stacked.
**R16** 3-2-1-GO countdown, gate arch dissolves as a whole and early, OFF ROAD threshold 8.5 m,
HUD decluttered (banners moved to the bottom band), pale gravel lane edges painted into
`dirtTex`, milestone posts sunk, a real loss card, debug cameras re-framed.

## Round 17 - focus: visual quality and art direction

### The 10 worst problems, found by playing 8+ screenshots
1. **A tree could hand you a top-down camera.** The foliage-avoidance candidate list craned the
   eye up to 3.4x (24 m) while keeping a 21 m boom. From there the trailer sat ~35 deg below the
   aim axis in a 28 deg half-fov, so the load was ALWAYS off the bottom edge - and it happened in
   ordinary play, not just in a rare corner case (2 of 6 screenshots had a cropped rig).
2. **The whole world was one saturated sheet of green.** A 48x62 m hash resolved to "mostly
   meadow", so from the cab there was no field structure at all: no boundaries, no furrows, no
   tonal change until the fog.
3. **The turf was cottage cheese.** 46% of `groundTex` flecks were near-white straw over a
   near-white base, so the grass read as pale blotches rather than pasture.
4. **Everything was washed out.** Fog started at 105 m (half of every field was already 40% haze)
   and exposure was 1.16 on top of a 3.1 sun, so the frame had no blacks and no colour.
5. **The horizon was a single pale wash.** Three hill rings, all pale blue-grey, no depth
   separation, and a hard line where they met the sky.
6. **The right edge was three unrelated objects**: a bare floating dial, a wood score chip 26 px
   under it with a gap, and nothing tying the corner together. It read as stickers.
7. **The toast and the OFF ROAD banner sat dead centre bottom** - exactly on top of the trailer
   and its load, so every message covered the thing you were watching.
8. **The checkpoint arch was two sticks and a plank.** At 60 m it was a scratch on the screen
   with unreadable text; no silhouette, no mass.
9. **The menu's background scene was the same flat green slab**, and the panel is one huge opaque
   brown rectangle covering half the frame.
10. **Ground vertex colours were initialised to black.** (Found by testing: I deleted the only
    assignment to `c` in the ground loop while re-writing the palette and the entire terrain past
    200 m went black. Worth writing down because it is exactly the kind of edit that ships.)

### What changed
- **Foliage avoidance no longer changes the composition.** `CANDS` is now
  `[backScale, upScale, sideOffset]` and every candidate keeps the boom/eye ratio (~0.34) - the
  camera **dodges sideways around the canopy instead of craning over it**, and it eases back with
  `camSide`. Max eye height is 1.14x instead of 3.4x, so the framing angle (and therefore the
  composition) is now identical everywhere.
- **Hill crests no longer throw the rig off screen**: the terrain `lift` that raises the eye is
  now fed 55% into the aim point, so the whole rig stays in the lower third on a climb.
- **NEW: a 2048 px world-aligned "macro" map for the terrain.** `macroTex()` paints the entire
  1500x1900 m ground once at ~0.75 m/px: six paddock treatments (rough pasture, deep pasture,
  dry grass, wheat stubble, plough, rushy verge) on a 30x34 m grid, **dark hedgerow seams drawn
  on every boundary between two different paddocks**, 3 m plough furrows, 5 m mown stripes, worn
  dry patches and scattered bracken. It is folded into `<map_fragment>` via `onBeforeCompile`
  (MeshLambertMaterial has one map slot) and multiplied in linear space. Costs nothing per frame
  and finally gives the ground a structure you can read at 200 m.
- **Ground palette rebuilt.** Vertex colour is now only the slow large-scale drift (base meadow
  lerped to deep grass / dry hillside); all the field structure comes from the macro map.
  `groundTex` base dropped from `#eef2e2` to `#dfe8cf` and the fleck mix is now 34/32/22/12
  mostly-dark instead of 46% near-white.
- **Colour and air**: exposure 1.16 -> 1.05, grade saturation 1.06 -> 1.15, vignette 0.40 -> 0.42,
  fog 105/620 -> 190/820 m. Four hill rings instead of three, each darker and greener the closer
  it is, so the horizon has real depth instead of one pale band.
- **Right edge is one instrument panel**: `#rcol` (oak, brass hairline) now holds the dial, the
  score and the combo chip in a single column. No floating stickers.
- **Messages moved out of the sightline**: `#toast` and `#warn` now live in the empty left gutter
  (left:18, bottom 56 / 106, left-aligned, slide up on enter). The centre-bottom of the screen is
  only ever the rig.
- **Checkpoint arch has timber mass**: posts 0.44 m, bigger footings and lamp cubes, a taller
  1.5 m plank, and diagonal knee braces under it so it reads as a structure from 60 m away.

### Verified this round
Menu -> contract 1 -> countdown -> launch -> cruise -> handbrake -> gate pass (perfect line) ->
off-road + BACK ON THE LANE -> warp to 90% -> delivery -> win card (RANK B, 2 stars, best score,
contract 2 unlocked) -> pause/resume -> restart. Zero console errors on every run.

### Still weak (start the next round here)
- **The near-field meadow is still printed.** No blade geometry beyond the verge bank; the first
  20 m of grass is texture only. Real (instanced, swaying) grass in the near band is the single
  biggest remaining art gap.
- **The macro quilt is subtle.** Seams read at 40-80 m but the paddock tints are close enough in
  value that a field boundary can still be easy to miss. Widen the tonal spread between adjacent
  paddock types (and make sure no two neighbours are both green).
- **The crop fields (`FIELDS`) are separate geometry and ignore the macro map**, so a wheat field
  still has a hard rectangular edge and a wall of hedge blobs. They should be feathered into the
  surrounding paddock.
- **The road is blown out** at speed - the sun + grade push the dirt past 1.0 and the wheel ruts
  disappear. Needs its own exposure or a darker albedo.
- **Still ONE route and one mode.** Sixteen contracts on the same 866 m lane; nothing after 48
  stars. Still by far the biggest *gameplay* gap - a second track, or a lap/time-attack mode.
- **Steering is still binary** (A/D are on/off): no analog ramp, no counter-steer assist.
- **The trailer is still not pulled back by the verge assist** (carried from R11).
- **The gate fade is still a dissolve.** A depth-tested "see-through near the lens" shader, or no
  arch at all, would be the real fix.
- **Bulls are still hard to see** at 40 m and charge in a straight line with no tell.
- **The menu panel is one big opaque brown slab** covering half the frame; the rig behind it is
  parked on grass rather than on the lane.
- **Sound has never been heard by a human**; perf only verified in headless Chrome.
