# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 6 floors, combos up to x5, 3 hearts, 1-3 stars per floor, best score saved.

## Round 0 (original build)
First version: WASD + drag-look + click-snap, 6 seeded floors, chandeliers, portraits, particle
pool, Web Audio, level select with stars/locks, `#all`. Notes at the time flagged: weak sprinter
telegraph, subtle flashlight, no pause, straight-line ghost pathing, untested par times.

## Round 1 — bugs, controls, camera and game feel
Played it with 12+ screenshots (menu, level select, floor starts, mid-game, hurt, lose, win,
floor 3/4/6, spirit sense, pause). The 10 worst problems found, and what I did:

1. **W/S were inverted.** The movement basis was `wx = ix*cos - iz*sin` etc, so W walked you
   backwards into the wall behind you. Rewrote the basis (right = (cos,-sin), forward = (-sin,-cos))
   and verified with `__dbg` that W now decreases z and A decreases x.
2. **Everything was black.** Walls/ceiling were near-black; only a dim floor pool. New lighting:
   brighter textures (damask wallpaper, plank floor, ceiling planks), 3 chandeliers + 4 wall
   sconces with flickering point lights, a soft personal lantern on the camera, exposure 1.05 -> 1.22,
   fog cut ~20% per floor, plus a static frame vignette and a warm centre haze.
3. **The wisps looked like eggs / marshmallows.** Rebuilt them: lathe spectre with an animated
   vertex shader (sway, tattered hem scallop, squash for the wind-up), additive fresnel-rim shader
   instead of an opaque glow ball, bigger glowing eyes with glow sprites, a dark ground blob,
   a floating height so the tail hem shows, and a particle trail. They now read as spirits.
4. **Aim had zero feedback.** Added a live lock-on: brackets snap open, a tracking ring with the
   target's distance sits on the wisp, a blip on new lock, a white hit-marker X on a hit and a
   "MISS" pop on a whiff. The flash bar pulses + chimes when it recharges.
5. **Controls.** Pointer lock on level start (drag-look fallback if it is refused), sensitivity
   slider saved to localStorage, Shift to sprint (FOV kick + faster bob), Q for spirit sense,
   P/Esc to pause, keys cleared on blur/tab-hide.
6. **The snap cone was 19 deg and one click could clear a floor.** Cone tightened to ~11.5 deg,
   range 30 -> 26 m, and spawns are now spread (>=10 m apart, >=17 m from the player) with only
   the first wisp scripted ahead for an instant, satisfying first snap.
7. **No way to find the last wisps.** Spirit Sense: 3 charges per floor, expands a ring, marks
   every remaining wisp through walls for 4 s and shows edge arrows; arrows also appear
   permanently when 2 or fewer are left.
8. **Getting hit was invisible and jarring** (the ghost teleported 5 m away, ghosts flickered at
   random opacity). Now: timed knockback + stun, directional red damage arc, red edge pulse,
   heart shake, hit-stop, camera shake. No random flicker any more.
9. **Full-screen white flash + 2 extra clicks before playing.** Shutter is now a short radial
   burst; overlays are translucent with the live 3D scene behind; HUNT starts the highest unlocked
   floor in one click; locked level cards shake and deny instead of doing nothing.
10. **Janky camera and no pause.** Smoothed noise-based shake (no per-frame random jitter),
    strafing bank, sprint FOV, hit-stop, pause overlay, and a 4 s grace period at the start of a
    floor so the first 10 seconds are calm while you learn.

Bonus bugs found while re-reading: the sprinter's dash timer started as `undefined` (NaN), so
purple wisps **never** wound up or dashed — fixed and they now leave a red trail mid-dash;
ghosts used to swallow the camera at point-blank range, so the body now fades out (eyes stay);
resuming from pause could drop you straight into a wisp, so resume grants 1.2 s invulnerability
and shoves anything close backwards.

Also: capture rings + a real point-light flash on every capture, bloom kick, floating text no
longer stacks on top of itself, ghosts steer around pillars, wisps separate instead of stacking,
ghosts fade out when they are in your face, per-level texture/material disposal, fps readout with
`#dbg`, `window.__dbg()` / `window.__aim()` test hooks (aim only works with `#dbg`).

## Still weak (start the next round here)
- **The volumetric flashlight beam is not solved.** A cone mesh attached at the camera is invisible
  (nothing renders while the camera sits inside it — verified with wireframe, solid and
  depth-test-off experiments); offset in front it reads as a ring/blob. Currently faked with a
  340-point dust volume that follows the view + a CSS haze. A screen-space radial "godray" pass or
  a properly oriented shader beam is still worth trying.
- **The sprinter wind-up is still hard to read.** It now works (squash + red body charge + hiss +
  red dash trail) but I could only catch it indirectly in screenshots; a stronger tell (a red eye
  flare reflected in the HUD, or a floor scorch under the wisp) would make it fair on later floors.
- **Ghost silhouette is still onion-shaped** up close — the head is a rounded dome. A hood/cowl
  shape or a torn hem with more variance would sell it more.
- **Finding the last wisp on big floors is still a slog.** Sense only has 3 charges; maybe a
  cheap passive "cold spot" hum that gets louder as you get closer would help.
- **No difficulty options / no endless mode.** Floors 5-6 are just more of the same with faster
  wisps; a new mechanic per floor (splitting wisps, mirrors, a hunter wisp) would add variety.
- **No music**, only a low drone; the win/lose stingers are fine but the loop could use tension.
- Level pars are still guesses — no human has played a full 6-floor run at speed.
