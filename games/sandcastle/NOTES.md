# Sandcastle Defense — notes

## Pitch
Beach tower defense. Crabs, hermit crabs, gulls and a crowned King Crab burst from burrows
on a small tropical island and march at your sandcastle; you place sand walls, bucket cannons
(water drops) and beachball mortars (AoE) to stop them. Fixed angled orbit camera over a fully
3D island: palms, foam rings, drifting clouds, waving flag, animated sea.

- Hook (10 s): burrows rumble, crabs pop out and scuttle toward the castle while you slap a
  cannon into the sand — instant goal, instant threat.
- Core loop: 8 beaches, 3-5 waves each, shell economy (kills + wave bonuses) funds denser
  defenses; 1-3 stars by remaining castle HP, saved per level, next level unlocks.
- Different from everything in the registry: only TD, only mouse-placement, only fixed orbit
  cam, only toy-beach art (checked vs IDEAS.md + factory files before starting).
- Avoids old mistakes: burrow telegraphs (mound shake + sand puff + squeak 0.8 s before spawn);
  win/lose/stars/level-select from day 1 (the neon sin); pooled particles/chunks/rings/floats,
  no per-frame allocation; camera framed with margin, nothing to clip into; hash debug hooks
  (#lvlN/#win/#lose/#cast/#dbg) used to verify every flow instead of guessing.

## Built
- 3 building types with distinct silhouettes (wall block, blue bucket turret that tracks and
  recoils, yellow mortar with visible beachball), 4 enemy types (crab, fast hermit, wall-ignoring
  flying gull with ground shadow, crowned boss), wall-blocking AI, lead-targeted drops and
  predictive mortar lobs with AoE ring splash.
- VFX: sand bursts on spawn/place/kill, chunk debris (InstancedMesh), water splashes, expanding
  splash rings, floating +shell text, camera shake, hit-stop, red vignette + shake on castle
  hits, win confetti bursts, waving flag, pulsing foam rings, drifting clouds.
- Web Audio synth sfx (place, shoot, splat, thump, squeak, pop, boom, horn, win/lose jingles).
- Full flow: menu -> level select (stars/locks) -> play -> win/lose panel (Retry/Next/Beaches),
  localStorage save, `#all` unlock.

## Still weak
- Enemies attacking the far side of the castle are partly hidden behind it; a small "!" marker
  over occluded attackers or a shorter castle would help.
- No pause key, no tower sell/upgrade, no speed-up button — TD players expect those.
- Mortar lob has no shadow on the ground under the landing spot (only a telegraph after landing);
  a target ring during flight would make AoE feel fairer.
- Wave pacing tuned by math (bucket DPS 16 vs crab 34 hp) but never played end-to-end on a fast
  machine — headless CI runs at 8-30 fps, so long-wave feel is unverified.
- Gull waves may feel unfair since walls cannot block them; needs a hint line in level 3 intro.
