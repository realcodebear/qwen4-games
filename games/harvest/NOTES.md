# Harvest Day - round notes

R1 start screen, fences, collisions, mud, wheat rebuild, grain economy, barn
guidance, minimap, day timer + ranks, driving feel, audio, camera re-tune.
R2 (kept): full art pass - ACES + bloom, brighter wheat, stubble, steep 3/4
chase cam + sight-line guard, new skies, mountains/clouds/trees/pond/windmill/
yard props, glassmorphism HUD. R3/R4 (kept): 10-level campaign with shapes,
stars, skins, localStorage, golden sheaves, chain multiplier, popups, load
count, per-level goals and clocks.
R5 (kept): wheat reshaped into slim stalks + tapered ear, plots enlarged to
fill the yard, sky/fog matched, neighbouring farms + hedgerows, camera raised.

## Round 6 (this round) - focus: bugs, controls, camera, game feel
Playtested with 8+ screenshots: menu, first seconds of play, driving, turning,
all 3 cameras, day + sunset, auto drive, win panel, fail panel, restart.

### The 10 worst problems found at the start of the round
1. **No sky in the chase camera at all.** The follow rig pitched the camera
   29 deg down with a 56 deg FOV, so the horizon sat above the top edge of the
   screen. Every gameplay shot was ground and haze.
2. **Wheat still read as yellow cheese wedges.** Five wide stacked boxes per
   cell = a stepped pyramid, flat saturated yellow, identical grid rhythm.
3. **The cut swath was a field of flat brown diamonds** - the old "stubble"
   was the same head geometry squashed and widened 1.32x, so harvested ground
   looked like scattered rubble plates.
4. **The horizon was a grey-green wash**: fog near/far were 420/1150 so the
   mountains at r 430-620 were only 25% fogged and read as grey lumps.
5. **The dust puffs were giant pale cubes.** puffPool boxes were 0.6 units and
   spawned at scale 1.2-2.2 (up to 1.3 units) at 42% opacity - behind the
   header they looked like a trail of white rubble.
6. **Steering was dead at low speed** (authority ramped from 0 at 0 km/h) and
   the wheel wound on slowly, so lining up a row took two attempts.
7. **The camera never reacted to what it was doing** - no shake, roll or FOV
   change while cutting, so driving through wheat felt like driving on grass.
8. **The barn gave no guidance until the tank was 80% full**, by which time you
   had 20 s of clock left and no idea where the pad was.
9. **The menu backdrop was an ugly top-down of the plot** with the grey
   mountains in shot and the combine invisible; the overlay was so dark it
   looked like a bug.
10. **The overview camera turned the whole world to milk** because it sits 140
    units up while the fog was tuned for a ground-level camera.

### What changed
- **Camera rebuilt for feel.** Follow rig is now CAM_Y 13.4 / D 20.5 / look 16
  ahead at y 3.0 -> a 15 deg pitch, so the machine, the header, the swath and a
  real band of sky are all in frame. Distance grows with speed (+0.24/unit),
  FOV 55 -> 64 with speed, the camera rolls 2 deg into corners, and cutting
  wheat adds a continuous low rumble (`cutShake`) on top of the impact shake.
- **Wheat rebuilt again, as a tuft**: three grain ears at different heights and
  offsets plus four thin leaf spikes, drawn with a steeper baked base-to-tip
  gradient. 13 boxes per plant, ~60 fps. Colour pushed to warm gold (H .103,
  S .95, L .38-.55) with the old three-frequency patchiness kept.
- **Stubble is its own InstancedMesh** (3 short spikes, 0.35 units) in pale
  straw; cut cells now zero the stalk and head instead of squashing them into
  plates. The harvested strip reads as dark soil with straw stubble.
- **Sky/horizon**: fog near/far 150/620 (day) and 170/680 (sunset) with the fog
  colour identical to the sky horizon, mountains lowered to 30-74 units, moved
  out to r 470-660 and tinted blue-grey, so the horizon is soft blue haze.
- **Dust puffs** shrunk to 0.4 units at 30% opacity; skid dust added when the
  machine is wound over above 6.5 speed.
- **Steering**: input damping 17 on / 22 off, authority floor 0.2 so you can
  always nudge the machine into line, turn rate 2.55 rad/s easing to 1.48.
- **Guidance**: the unload pad ring, beacon beam and the BARN arrow now appear
  at 45% tank instead of 80%.
- **Menu**: low orbiting camera at the combine's shoulder with sky in shot;
  overlay lightened (blur 1.5px, max dark 0.52).
- **Per-camera fog**: the overview lerps the fog out to 2.6x range so the farm
  stays readable from 140 units up.

### Still weak (start the next round here)
- **The wheat tuft is still recognisably boxy up close** - from the chase cam
  it reads as wheat, but a cinematic pass shows spikes. A crossed-plane canopy
  with a wind shader would fix it properly.
- **The soil in the swath is very dark chocolate**; the stubble reads but the
  contrast is a little muddy. A lighter tilled texture + a straw windrow ridge
  along each pass would sell the harvest more.
- **Auto drive still wanders on the headland U-turns** on the big square
  plots (it cuts a clean serpentine in the middle but drifts a metre or two
  over the fence at the ends).
- **The header is hard to read from behind** - it is the same red as the
  body trim and disappears against the crop at sunset. A bright yellow cutter
  bar and a header-down shadow would help.
- **No cut-scene for level start**: the machine just appears; a 1 s "engine
  start" beat (reel spin-up, exhaust puff, camera sweep) would make the first
  10 seconds land harder.
- Sunset still costs ~15% of the frame budget versus day in headless Chrome.
- `window.__h` debug hook is still in the file.
- Sound mix is still unverifiable headless.
