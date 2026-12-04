# Hay Run - round notes

## Earlier rounds (summary)
**R1** start screen, analog steering wheel, stable suspension, solid colliders + spatial hash,
chase camera, delivery sequence + stars, engine audio, particles, milestone posts, first HUD.
**R2** art direction: ACES + bloom + grade, PMREM env, sky shader, hill rings, clouds, patchwork
ground, textured road, `groundH()`, wind-swayed crossed-quad grass, round bales, detailed
tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R3** camera framing, off-road rumble, load warnings + GRIP bar.
**R4** turned the endless drive into a campaign: 8 contracts (quota + clock + load), score/combo,
stars + best score in localStorage, level-select grid, golden prize bales, mud, logs, cattle +
horn, clean-driving combo, hit-stop, floating score, rain/fog/night looks, rebuilt river valley
and bridge, new landmarks.

## Round 5 - focus: full playthrough polish (start -> win/lose -> restart)

### The 10 worst problems (found by playing every screen with an autopilot)
1. **The score was broken and the win card showed no stars.** `showResult()` never set
   `state='over'`, so the frame loop kept calling `showCard` 60x a second: a 2,626 point perfect
   run was displayed and saved as **826,762**, and the star icons were rebuilt every frame so the
   pop animation restarted forever and the three stars were invisible (scale 0).
2. **Contract 8 (night) was unplayable.** The road was a black smear, the headlights did nothing
   and the countryside stayed bright noon green under a grey sky.
3. **The camera was too close and low**: the rig filled the bottom third, the trailer was cut off
   on hills and the tractor hid the road ahead.
4. **The river was a blue carpet on the field.** A 10 m cliff channel meant the water sheet's own
   rectangular edge was visible from the road, and the water was a saturated cyan "swimming pool".
5. **The hay bales read as golden barrels** - saturated yellow, thick black twine bands, and they
   stood so tall they hid the whole tractor.
6. **The road was covered in white speckle** (520 bright grey gravel dots) that looked like snow.
7. **The grass read as green X scribbles** and the flowers were 1.5 m tall white daisies; the
   verge had a red-and-white post every 12 m like picket-fence clutter.
8. **The floating score text was huge** (+200 CLEAN at 34 px sat on top of the tractor).
9. **The toast had no background**, so "slow down to pick it up" was unreadable over a lit field,
   and the key chips stayed on screen over the game-over card.
10. **Small breakages**: the start-screen orbit cropped the trailer, the START button stayed on
    contract 1 after returning to the menu, the wet road rendered near-white (env map), the log
    hazards were almost black, and mud decals floated in the air on slopes.

### What changed
- `showCard()` now sets `state='over'` first (fixes 1). Stars use `animation: ... both` with
  explicit from/to keyframes and a `win` variant, so they are visible even if animations stall.
- **Night reworked**: brighter moon ambient + fill, exposure 1.42, headlights 900 cd with decay
  1.05 / 95 m and a stronger beam cone, and a new weather pass that re-tints the foliage, trunk,
  ground, field-grass and roadside grass towards moonlight so the farm is blue at night, not green.
- **Camera**: 21 m back / 9 m up (was 18.4 / 7.5), aim point 10 m ahead of the tractor and less
  centred on the trailer, reset starts the camera at the settled distance so there is no pop.
- **River rebuilt**: a wide gently-sloping channel (48 m) instead of a cliff, the water sheet is
  now 3.4x the valley half width so its edge is always buried under the bank, deeper blue-green
  water with less emissive, mud + silt vertex colours on the banks, reeds right at the waterline,
  bridge deck height taken from the bank 21 m out and a longer approach ramp.
- **Bales**: duller ochre straw texture with 2200 fibres, thin dark twine, smaller (1.40 x 1.06 x
  1.46) so the tractor stays visible behind the load.
- Road gravel cut from 520 to 170 warm low-contrast dots; wet road darkened and its env-map
  intensity cut so rain reads as wet dirt, not concrete.
- Grass clumps: denser blade texture with a soft radial tussock at the foot (no more X), smaller
  flowers (0.6 m), milestone posts every 70 m instead of 25 m.
- Floating text 22/34 px -> 17/25 px; toast is now a wooden pill; key chips hide on the result
  card; the menu keeps the START button on the selected contract; the menu orbit is pulled back so
  the whole rig is in frame; logs are lighter bark.

### Still weak (start the next round here)
- **The route is still the same 850 m ribbon for all 8 contracts.** Only weather and the hazard
  list change. Two or three real road shapes would be the biggest remaining jump in depth.
- **Balance is untested by a human.** The autopilot needs ~120 s for contract 1 against a 115 s
  clock, so a careless player will fail contract 1 repeatedly; the quotas and clocks have never
  been tuned by someone actually playing.
- **Steering is still the only skill** - no gears, no reason to lift off except the load.
- **Golden bales are still easy to miss**: the marker is a dot on the route bar plus an additive
  shaft; a "golden bale 40 m ahead" chip or a minimap would fix it.
- **Mud still has no clear "you are in it" feedback** beyond spray and a jolt.
- **Sound has never been heard** (headless), and the engine note is still one saw + sub.
- **The delivery sequence at the barn was never looked at closely** - it works, but the bales
  unload off-screen and the yard has no camera work.
- **Perf is only measured in headless** (60 fps reported, but Chrome throttles rAF there); the
  real cost of 10k grass instances + composer + the speed shader is unverified.
- Hazards (logs, rocks, cattle) have no visibility aid at night or in fog; only the headlight
  pool reveals them, which is fair but harsh on contracts 7 and 8.
