# Kaiju! Toy City Rampage - marathon 21

## Pitch
You are a 15-unit-tall (40 m "toy scale") monster loose in a sunny tilt-shift toy metropolis.
WASD to lumber around, SPACE to leap (hold = higher), SPACE again mid-air to SLAM.
**Walking straight through a building crushes it** - that trample is the core verb, the slam is
the burst. Flatten X% of the city before the clock dies; the army (tanks, dive-bombing jets,
missile helis) fights back and escalates as you wreck more. Stars for speed + HP kept.

## Round 1 (this round) - bugs, controls, camera, game feel
The old build was structurally fine but played badly. Ten problems found by playing it with
shot.mjs and looking at every PNG:

1. **Camera glued to the monster's back / inside geometry.** Occlusion pull-in to 13 units made
   the kaiju fill the frame; turning could swing the camera in front of it. Unplayable framing.
2. **Nothing to destroy in the first 10 s.** Spawn was cleared to r=16 while the slam radius was
   15, so the first slam always hit empty road - the promised hook never happened.
3. **Buildings were flat untextured boxes** - one box per building, no windows, no roofs, no
   skyline variation. Read as a prototype, not a toy metropolis.
4. **The monster was a box-pile** (green turtle from behind): no neck, no jaw, legs invisible
   from the chase view, a huge cone tail dragging on the ground, no walk cycle.
5. **Mushy controls.** WASD was relative to the monster's yaw which itself chased the input, so
   W could drive you backwards on screen; accel lerp dt*8 felt slow; jump apex 6 units.
6. **Buildings blocked the monster.** A 40 m kaiju was stopped dead by a 10 m box with no damage,
   no sound, no feedback.
7. **Enemies were invisible and irrelevant.** Jets flew at y=32 outside the frustum and dropped
   bombs on a fixed road line 16 m away from you; tank lasers were 1 px; helis orbited off-frame.
   Damage felt arbitrary.
8. **No pause, no restart key**, no auto-pause on focus loss.
9. **HUD was bland and uninformative** - money had no purpose, no combo, no way to find targets,
   the level-name banner sat in the middle of the action.
10. **Static world**: cars never respawned, collapsed blocks left a tiny dark pad that looked
    like a bug, no escalation, menus murky, win panel buttons stacked vertically.

### What changed (whole systems rewritten)
- **Camera** (new `updateCamera`): crane/orbit solver. Each frame it samples 12 candidate angles
  around the kaiju, tests the camera arm against building AABBs and picks the clearest: crane up
  over the roof (lift up to 28), slide round, or pull in - with a penalty for endings pressed
  against a wall. Fast pull-in / slow release smoothing, position lerp, FOV kick (slam/sprint/win),
  turn roll, decaying positional shake. Base dist 41, height 23, fov 59.
- **Controls**: camera-relative WASD, accel `1-0.0009^dt` (~0.15 s to top speed), fast friction
  stop, variable jump height (hold SPACE = low gravity for 0.36 s), slam dive at -56 with
  heavy gravity, lean into turns, trample drag (0.62x speed inside a building).
- **Destruction**: building collision removed and replaced with **trample damage** (130+9*speed
  per second while grounded, 90/s while ramming in the air). Slam radius 24, 210 -> 80 damage by
  distance. Buildings wobble, flash white, then topple (tilt + sink) into a rubble slab with a
  scorch decal, debris, dust, fire and a shockwave.
- **City**: window texture built on a canvas with a **per-instance UV scale attribute** injected
  via `onBeforeCompile` (windows stay world-sized on every box), roof cap instanced mesh,
  antennas on towers, concrete lot pads, park blocks with trees, spawn plaza ring, denser
  1-3 buildings per block, downtown height falloff, **per-level city seed**, guaranteed ring of
  four starter towers at r=19 so the first slam always connects.
- **Monster**: full rig - torso group, neck+head with hinged jaw, eyes/brows/horns, 4 legs with
  claws, 2 arms with forearms and claws, 4-segment nested tail, 6 back plates. Diagonal walk
  cycle, body bob, lean, tail whip, squash-and-stretch, crouch on landing, slam pose (arms up,
  jaw open), roar on level start.
- **Enemies**: jets now orbit over the kaiju, then bomb its *predicted* position (red ground
  markers + off-screen arrows); tanks drive to range, aim with a thick pulsing laser and an
  impact marker, then fire leading shells; helis orbit at 30 with searchlight cones and dodgeable
  homing missiles. A global **fire gate** (`S.fireGate`, gap 2.4 - 0.22*level) stops the whole
  army locking on at once - that was killing the player in 15 s.
- **HUD**: goal chip with progress bar, chain multiplier chip (+$%), alert chip, HP bar with hit
  shake, **canvas minimap** (buildings/enemies/heading), off-screen threat arrows, money tick,
  slam-ready charge bar, hint that fades after 9 s, banner moved out of the play area.
- **Flow**: P/ESC pause panel, R restart, auto-pause on blur, best scores per level, 4th skin at
  14 stars, 3x2 level grid with army/time info, horizontal end-panel buttons, escalation waves
  (+1 tank at 18%, +1 jet at 45% of the city) , brighter menus with blur.
- **Difficulty retune** after measuring: targets 17/19/21/23/25/27% over 85-115 s, fewer helis
  and jets on the mid levels, damage per hit cut (shell 9, bomb 14, missile 12), fire gap
  2.7 - 0.22*level, out-of-combat regen 3.2/s. Standing perfectly still on level 6 now dies in
  ~12 s (should), a moving player has room to breathe.

Verified by shots: start, select (+`#all`), first 10 s of play, run, jump, slam, trample chain
x4, tanks/jets/helis at level 5 (dusk), pause, win (3 stars), lose. 60 fps, ~230 draw calls,
~100k tris, zero console errors over ~20 runs.

## Still weak (start the next round here)
- **Camera can still be crowded** in the densest blocks: the solver picks the least-bad angle
  (12 candidates, crane/orbit/pull-in, endpoint penalty +15 units) but a tower right beside the
  camera can still eat a third of the frame. Next step: x-ray fade on the true occluder, or a
  short "look around" auto-orbit while idle.
- **Destruction rate is path-dependent**: a straight run down empty streets gives ~0.4
  buildings/s, a good slam route 1.2/s+. Levels are tuned by measurement, not by a human pass;
  level 6 (27% of ~140 blocks in 115 s) is the one to playtest first.
- **No audio check** - everything is headless. Mix, volume balance and the roar/jet sounds are
  untested by ear.
- **No touch/gamepad controls.**
- Trees, street props and the hedge are indestructible - the kaiju walks through them silently.
- Cars respawn but there are no pedestrians, so the streets feel emptier than they should.
- The monster still has no spine bend or head-turn-look-at; the walk cycle is procedural sine.
- Minimap does not show the destruction goal direction (no hint where the densest blocks are).
