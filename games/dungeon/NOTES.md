# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash in a wide arc, Shift/RMB dash-roll with i-frames. Clear the room -> portal opens at the far
wall -> ride it down. 8 hand-built depths (slime -> bat -> skeleton -> archer -> Slime King ->
charging knight -> swarm -> Stone Golem) then Endless Depths with scaling hp/speed. Stars: 0 hits=3,
<=2 hits=2. Gold drops as physical coins you vacuum up; time bonus per clear; best saved in
localStorage; level select with locks, enemy icons and per-depth descriptions; `#all` cheat hash.

**Why different**: melee combat with a 3/4 follow camera; bright readable stone crypt (gold/teal),
not foggy horror.

## Earlier rounds (summary)
- Built the whole skeleton (menu -> select -> play -> win/lose), 7 enemy AIs, pooled VFX, WebAudio
  sfx, endless mode, localStorage stars/gold, debug hooks (`#lvlN/#win/#lose`, window.DBG).
- Lessons kept: near wall must stay low or it hides the player; attack must fire on mousedown, not
  only while held; RoomEnvironment at ~0.13 or the crypt goes beige; hoppers need separation;
  boss handles must be set at spawn or the HP bar never appears; verify sub-0.3s effects with a
  forced long-lived debug version (normal shots always miss them).

## Round 1 (this marathon) — the 10 worst things, and what I did
1. **Floor/walls were a giant black grout grid** — read as bathroom tile, dominated every frame.
   Rewrote `stoneTex` (512px, rounded flagstones, bevel gradient, mottling, cracks, moss, mortar
   speckle) and added a radial AO plane over the floor, an outer stone floor + crypt "shell" boxes
   so the camera never reveals a black void, and a tighter fog range.
2. **Camera was too high/far and cropped the room** (far wall and near wall both cut). Rewrote it:
   fixed 3/4 dir (0,.80,.60) at 15.4u (grows for boss rooms), cursor look-ahead, room-bounds
   clamping, smoother separate look-at lerp, FOV punch on dash (+5) and on hurt (-4), squared-off
   shake. The whole room incl. far wall is now in frame.
3. **Sword trail was a blown-out white blob** that hid the hero. Rebuilt as a tapered crescent
   (custom shader, `aT` sweep fade x `aR` radial band), it now *sweeps* across the swing over
   0.24s, additive but capped, and bloom was cut to 0.34/0.5/0.9 so nothing blows out.
4. **Bosses were unreadable white blobs** (emissive + bloom + huge sparks). Slime King got a dark
   core, real crown + spikes, scale 1.6; the Golem was rebuilt from flat-shaded rock chunks with
   glowing eyes/cracks and is now genuinely huge; all kill/summon spark sizes cut.
5. **The first seconds were unfair** — enemies spawned ~7m away and were on you in 2s. Now: spawn
   >=9m in the far half, second half of the horde delayed, a 2.2s `LV.grace` where foes shuffle at
   30% speed and cannot attack, 1.6s start invulnerability, and depth 1 has 4 slimes not 6.
6. **Nothing told you where your swing lands or what was winding up.** Added a soft floor wedge
   that only lights up when the slash would actually connect, a cursor dot, and *owned* ground
   telegraph rings for every wind-up (skeleton lunge, knight charge, archer shot, bat dive, golem
   slam, king summon) that pulse and grow. Wind-ups now plant the foe's feet.
7. **No pause, no way out, keys stuck after alt-tab.** Esc/P pause overlay (Resume/Restart/Select),
   window blur clears keys and pauses, Enter = continue on menu/win/lose, Esc backs out of select.
8. **The hero was a tiny unreadable speck and the i-frame blink made him flicker out.** Hero ring
   on the floor, a warm point light on him, run-cycle squash/stretch, dash afterimages, and the
   blink replaced by ring pulsing (he is never invisible now).
9. **Menu/level-select were bare rectangles.** Live crypt diorama orbits behind the menu, hero
   idles in it; select cards now have code-drawn enemy icons, a one-line description, foe/gold
   counts, stars, best gold, a NEW tag and an Endless card; menu shows total stars + deepest depth.
10. **Feel bugs**: per-frame `setTimeout` telegraph resets (fired on dead/recycled enemies) replaced
    by one `e.tel` timer driving tint+ring; hit flash destroyed base emissives (fixed with a cached
    material list); gold was an instant number, now physical coins with physics + magnet + heart
    drops; added a chain/combo counter with a gold multiplier, floating HP bars on multi-hit foes,
    a `steer()` nudge so foes slide around pillars, per-enemy contact cooldown + mutual shove,
    bigger hurt knockback, and per-level disposal of every geometry/material (was leaking).

## What is still weak (honest, for round 2)
- **Balance is guesswork.** No human playtesting; the horde still pins you in the middle of a room
  and 5 hearts may be too few for depth 7+. Needs a real difficulty pass and maybe a heal source.
- **Every depth looks identical.** Same crypt palette/props; no biome variety per depth.
- `steer()` only dodges one pillar at a time; a cluster can still wall the player in.
- Camera can still show the outer shell when you hug a side wall; no occlusion fade on pillars.
- Bat dive telegraph is 0.32s — probably still too fast to read at speed.
- Sound is untested by ear (headless). No music, no ambient crypt drone.
- Headless frame times are meaningless here (53-60ms even with bloom AND shadows disabled, on the
  empty menu too) — real-GPU perf is unverified.
- No touch/gamepad controls; no pause on tab-hide (only window blur); endless has no record screen.
- Sword-arm animation direction vs. the trail sweep was never verified frame by frame.
