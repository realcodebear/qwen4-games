# Kaiju! Toy City Rampage — marathon 21

## Pitch
You are a 40 m monster in a sunny tilt-shift toy metropolis. WASD to lumber around, SPACE to leap,
SPACE again mid-air to SLAM — shockwave flattens every block in radius, sends debris and dust flying,
and the army (tanks with laser-sighted shells, strafing jets with telegraphed bomb runs, missile
helis) fights back. Flatten X% of the city before the timer dies; win stars for speed + HP kept.

- **Hook in 10 s:** first stomp collapses a building with a $ popup, debris, shake and hit-stop.
- **Core loop:** pick a district -> 90-140 s rampage -> stars -> harder city with a new enemy type.
- **Different from every existing game:** no destruction game exists in the roster; genre (monster
  brawler/destruction), one-button-slam controls, low chase cam that makes buildings loom, and
  tilt-shift toy-city art are each new. Closest overlaps: WASD movement (ghosthunt) only.
- **Earlier mistakes avoided:** soft-round particle shader (aColor/aSize/aAlpha, no squares);
  spawn faces the city; camera raycasts against buildings with a minimum pull-in distance;
  every hazard telegraphed (tank red laser sight, jet red stripe + pulsing bomb rings, heli beacon +
  smoke trails); one writer per counter (the 0/1600 HUD bug was found and fixed same session);
  hit-stop + shake + popups on every kill; win/lose/start/select skeleton with #all unlock.

## What is built
- 6 levels with a difficulty curve (stomp -> tanks -> jets -> missiles -> all + tougher buildings),
  1-3 stars (win / keep >60% HP / finish with >22% time), localStorage bests, level select with
  locks, 3 monster skins unlocked at 3/7 total stars, number-key + click level jump.
- Full 3D city: ~110 instanced buildings (wobble on damage, shrink-to-rubble collapse, darkened
  rubble, fire glow + smoke columns), roads with dashes, parks with instanced trees, 34 AI-driven
  cars you can squash for cash, clouds, boundary hedges, CSS backdrop-filter tilt-shift bands.
- VFX: dual particle pools (dust + additive sparks), InstancedMesh debris chunks with spin and
  ground bounce, expanding shockwave rings, squash-and-stretch on landing, footstep dust + thumps,
  camera shake, hit-stop on kills, red hurt vignette, floating $ popups, Web Audio SFX for
  stomp/crash/honk/beep/boom/cash/win/lose.
- DBG hooks (start/win/kill/stomp/tankWarp/jetNow/heliWarp/jetsInfo/pos) — used heavily, kept.

## Verified by shots
start screen, level select + skins, gameplay framing, real stomp collapse (2/27, $312, debris),
tank laser fire (HP dropped), bomb rings + falling bombs + jet pass, heli + missile trail,
win panel (3 stars, next-level button), lose panel, zero console errors across ~15 runs.

## Still weak
- Difficulty is arithmetic, not playtested: level 1 (16 blocks/90 s) is likely easy, level 6
  (35% of ~110 blocks in 140 s) may be brutal — needs a human pass.
- The monster is a box-pile; a proper walk cycle or spine bend would sell the weight more.
- Jets are easy to ignore (they cross at 32 m); a dive-bomb variant that loiters would raise tension.
- No pause key, no touch controls, sound mix untested by ear (headless).
- Cars squash but never respawn, so late-level streets go quiet.
- Camera can still show a building corner when squeezed between two towers (min pull-in 13 helps
  but does not erase it).
