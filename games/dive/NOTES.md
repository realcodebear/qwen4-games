# DIVE — notes

## Pitch
Freefall ring-threading: you ARE the falling object. Mouse steers your rocket-kid, hold-click
boosts (fall faster = riskier line). Thread 16-28 spinning sky rings for combo multipliers,
dodge crows / storm clouds / wind gusts, and land on the beacon pad. 8 drops, 1-3 stars by ring
%, best % saved, #all unlocks.

Why different: no other game has a falling-player world — the camera, world and goal all move
vertically; genre (freefall acrobatics), controls (mouse-relative steering + hold boost),
camera (chase behind a falling avatar) and art (bright toon sky-circus) overlap at most one
axis with anything in the registry.

Earlier mistakes it avoids:
- Camera-inside-geometry: open sky world, no occluders near the fall path; decor clouds kept
  >=120 m from centre.
- Square Points sprites: every particle uses the shared soft radial canvas texture; streaks use
  an elongated soft gradient.
- Unreadable HUD: dark text on cream chips, tested against the brightest part of the scene.
- Invisible hazards: crows get a red halo sprite, storms pulse a red rim, gusts are bright cyan
  cones; 1.2-1.6 s spawn/hit invulnerability with blink.
- Unreachable goals: spawn sits directly over ring 1; star thresholds are % of rings, not score.
- Pooled particles (700) + instanced decor; no per-frame allocation.

## Built
Full skeleton (menu -> level select w/ stars+locks -> play -> win/lose), Web Audio wind whoosh
tracked to speed, pentatonic combo chimes, pooled bursts, wind-streak Points, jet trail, camera
shake/FOV kick, hit-stop + squash on damage, landing confetti, next-ring edge arrow (screen
projection with behind-camera handling), seeded per-level layouts so levels are learnable.

## Problems found while building
- Collect incremented S.got while HUD/win read LV.got — two counters, one writer. One data
  source per fact, typed in once.
- startLevel never set mode=play; the menu orbit camera kept rendering "the game". State
  machines need every transition written, verified in a shot immediately after.
- Console.warn is NOT surfaced by shot.mjs (only error/warning from page events, and warns did
  not arrive); console.error DID — debug with console.error when nothing shows up.
- Test clicks steer the player (mouse position from the click) — scripted runs must move the
  mouse to centre before judging ring collection.

## Still weak
- Crow hits were never observed in a scripted run (hard to aim); distances are by eye.
- No parachute/recovery after the last ring; the final 50 m is just falling.
- Decorative clouds can swallow the player for a moment with no feedback puff.
- Touch steering exists but is untested.
