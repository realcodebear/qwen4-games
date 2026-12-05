# Harvest Day - round notes

## Earlier rounds (condensed)
- R1 rules/feel: start screen, fences, collisions, mud, wheat rebuild, grain economy,
  barn guidance, minimap, day timer + ranks, driving feel, audio, camera.
- R2/R4 art + campaign: ACES + bloom, skies, mountains/clouds/pond/windmill, glass HUD;
  level shapes, stars, skins, localStorage, golden sheaves, chain multiplier, popups.
- R5-R7 world: slim stalks, bigger plots, neighbour farms + hedgerows, camera rebuilt,
  tilled soil texture, steering authority, GL-point dust pool.
- R8-R11 content: crows, night stage + headlights + fireflies, 16 levels, windrow mounds,
  real sheaf models, cut milestones, drill rows, medal chips.
- R12-R13 grade: crop regraded twice, real time-of-day tinting, sky rewritten, overview
  became an angled drone shot, cumulus clouds, contact shadows, HUD tightened.
- R14-R15 juice + grade: cut VFX rebuilt, off-field boundary fixed, unload tower + camera,
  HUD restructured, end-game pressure, dust/chaff darkened, grain ears stopped shadowing.
- R16 bugs/feel: crop regraded twice, drill rows structural, three-quarter chase rig,
  delivery rebuilt as a moment, ragged plot fringe, intro-cutting bug fixed.
- R17 art direction: canopy floor quad per cell, lighting rebalanced + warm rim light,
  sky gradient rewritten, pasture rebuilt, follow rig in polar space, bloom threshold up.
- R18 content: TUMBLEWEEDS (pooled instanced hazard), THE RIVAL FARM (clone combine,
  race bar, minimap ring, OVERTAKE banner), levels 17-21.
- R19 fun/depth: BONUS CONTRACTS - two deterministic side goals per field, live HUD block,
  banner + chime + payout on the win panel, best count per field on the card.
- R20 layout + rig: start screen rebuilt to fit 720p, chase rig lowered, hero light +
  per-panel emissive on the combine, crop AO ramp lifted, 60 fps restored.
- R21 THE CROP REBUILD: crossed vertical cards with a painted 34-blade canvas texture.
- R22 art direction pass: chaff slivers, sunset split warm/cool, barn pitched roof,
  mountains baked gradients, HUD re-skinned as barn wood, menus re-skinned.
- R23 content: SUPPLY CRATES (turbo / magnet / spare grain), BLITZ score-attack mode,
  HEXAGON field shape, five new fields (22-26), menu grid reflowed.
- R24 THE STORM: a moving rain cell that lodges the crop it passes (LODGED state: tipped,
  squashed, wet khaki, 45% fill, 75% score), telegraphed on HUD + minimap, grip loss +
  wind shove, cloud discs, slanted rain, bolt + thunder, three storm fields.
- R25 perf + full-playthrough polish: the windrow rebuild (packed instances, 40 tris
  instead of 372 - 1.16 M tris/frame became 150 k and cutting stopped costing fps),
  barn gables, camera standoff, crop regrade #4, pale stubble, crows re-plumaged,
  adaptive resolution, `window.__dbg()`.

## Round 26 (this round) - focus: bugs, controls, camera and game feel
Played ~24 PNGs: menu, the first 3 s of level 1 at 0.2 s intervals, follow / overview /
cinematic, mid-cut, a turn, the barn approach + unload, sunset, night, the win and lose
panels, level 9 (night + crows) and level 29 (storm).

### The 10 worst problems found
1. **Two full seconds of frozen input at the start of every level.** `state.intro = 2.0`
   gated `drive()` and `harvestStep()`, and the level camera swooped in from 62 units up.
   A key-hold probe measured 0.0 m of movement after 1.5 s of holding W. The very first
   thing a player does is press W and watch nothing happen.
2. **The chase camera hid the header.** CAM_Y 12.2 / CAM_D 19.5 was both too high and too
   far: the combine was a small toy and the red header - the only part of the machine that
   does anything - sat behind the cab in every frame. An orbit proved the header is clearly
   visible from a 3/4 angle, so it was purely the rig.
3. **A custom ShaderMaterial beacon blacked out the whole frame.** My first attempt at the
   barn beacon made the OVERVIEW render as a pure black canvas while still submitting 771
   draw calls and 154 k triangles. Three bisect runs to find; replaced with a canvas
   gradient texture. **Lesson: do not add raw ShaderMaterials to this file.**
4. **The overview camera was bolted to the world.** Fixed at (0,106,178) it did not follow
   the machine at all, so the combine was a 12-pixel speck at the bottom edge with the plot
   crammed into the lower half of the frame under a lot of empty sky.
5. **A 90-unit additive yellow column ran from the barn through the sky** to the top of the
   frame in every overview / sunset / night shot. With bloom it was the brightest thing on
   screen and read exactly like a rendering artifact.
6. **Night was unplayably dark.** The night overview was a black rectangle; you could not
   see the crop, the fence, the headland or the crows you were being told to chase.
7. **Escape deleted your run.** One stray keypress and a two-minute level went straight to
   the fields menu, and the game had no pause anywhere.
8. **The HUD never said how much grain was still standing in the plot.** You could cut 100%
   of a field and still fail the tonnage goal with no warning at any point.
9. **Half the controls were undiscoverable.** Space (brake), the mouse wheel (camera zoom)
   and T (sky) all worked and none of them were written down anywhere.
10. **The new rig's look-ahead pushed the machine out of frame.** With a 12.5-unit
    look-ahead the combine was cropped off the bottom-right corner at low speed, so the
    first impression of the rework was "the camera is broken".

### What changed
- **THE FIRST TEN SECONDS.** `state.intro` 2.0 -> 0.55 and it is now only a camera move:
  `drive()` and `harvestStep()` no longer test it, so W cuts on frame one. The level swoop
  starts 30 back / 21 up instead of 78 back / 62 up and `camInit` is re-seeded. Probe after
  the change: 0.2 t banked and 120 points scored inside the first 700 ms.
- **THE CHASE RIG, REBUILT AROUND THE HEADER.** CAM_Y 12.2 -> 12.0, CAM_D 19.5 -> 14.4,
  look-ahead 14 -> 6.5, side offset 6.5 -> 15.6 (a ~47 deg rear-quarter), look height
  2.4 -> 2.9. The clearance was worked out from the geometry: the ray from the lens over
  the header's top-front point must pass above the cab roof (y 4.9), which needs about 12
  units of height at 14.5 back - that is why every lower "closer is better" attempt still
  hid the header. The machine standoff clamp came down with it (17 -> 10.5, 8.5 -> 6.0) or
  it fought the new distance.
- **BEACON REBUILT.** 90-unit additive cylinder -> a 15-unit tapered plume with a painted
  vertical-alpha canvas gradient, opacity 0.16-0.28, gently pulsing. It now reads as glow
  over the silo instead of a laser through the sky.
- **THE OVERVIEW IS NOW A TACTICAL DRONE.** It eases to follow the machine (both the lens
  and the look target track a clamped fraction of where you are) at 88 up / 142 back, which
  keeps the whole plot, the barn and the horizon in frame with the machine at a readable
  size instead of pinned to the bottom edge.
- **TACTICAL MARKER.** A pulsing ground ring (7.6-9.6) plus a soft amber plume over the cab,
  faded in only while the overview is live, so the combine is findable from 150 units up.
- **NIGHT MADE PLAYABLE.** World tint 0.30/0.36/0.58 -> 0.50/0.57/0.78, sun 0.36 -> 0.58,
  hemi 0.38 -> 0.58, exposure 1.10 -> 1.22, fog pushed out and lifted. Field, fence and
  headland are readable now and it still reads as night.
- **REAL PAUSE.** Escape toggles a PAUSED panel (Resume / Back to fields) and freezes the
  whole simulation including the clock; keys clear on pause. Leaving the field is now a
  deliberate second click. R and the menu also clear the pause.
- **THE GOAL IS NOW HONEST.** The delivered row ends with `SHORT x.xt` (red) or `OK`
  (green), from `target - delivered - tank - (needTotal - cut) * TPC`, so you can always
  see whether the crop left in the field can still pay the tonnage.
- **Controls documented**: Space brake, T sky and wheel zoom added to the key row on the
  start screen; Esc relabelled "pause".

### Verified
Zero console errors on every run: fresh load with no `#all` (start -> harvest -> drive ->
Esc -> pause), `#all`, level 1 driven and won, level 9 night + crows, level 29 storm boot,
follow / overview / cinematic / sunset / night / unload, menu. 60 fps in menu, follow,
overview and while cutting (700-800 draw calls, 148-162 k triangles).

### Still weak (start the next round here)
- **The header still barely reads while you are cutting.** The wheat canopy is ~2.4-2.6
  tall and the header top is ~3.2, so from the chase cam the reel is level with the crop
  and the cutting itself is only legible as chaff and the swath behind. The real fix is to
  shorten CARD_H (or raise the header) so the reel sits clearly above the canopy.
- **The sky and the mountains are untouched since R22** and are still the flattest thing in
  the picture: a washed grey-blue band, hard polygon mountains, no blue in the daylight.
- **Draw calls 600-800** (714 on level 29). Fence, bales, trees, hedgerows and yard props
  are all separate meshes; merging the static world is the next real perf win.
- **The 47 deg rear-quarter is a compromise.** It shows the header but "forward" is diagonal
  on screen, which is slightly slower to read when lining up a row. Worth an A/B against a
  35 deg rig, or a shorter machine body.
- **Auto drive still ignores crates, blitz and the storm** (open since R24) - a demo run
  never shows the R23/R24 layers.
- **The bolt is a straight-ish white pole** with no ground light (open since R24).
- **The crop is still one painted blade texture**; drill rows are a colour band only.
- **Balance is still unplaytested by a human**, and sound has never been heard (headless).
