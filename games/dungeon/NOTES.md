# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. You are a knight in a torch-lit stone crypt: WASD to move,
mouse to aim, click/Space to slash in a wide arc, Shift/RMB to dash-roll through danger with
i-frames. Clear every foe in a room -> a portal opens at the far wall -> ride it to the next
depth. 8 hand-built depths (each adds a new foe: slime -> bat -> skeleton -> archer -> Slime
King boss -> charging knight -> mixed swarm -> Stone Golem boss), then endless "Depths" with
scaling hp/speed. Stars: 0 hits = 3, <=2 hits = 2. Gold + time bonus per clear, best saved in
localStorage, level-select with locks/unlocks, `#all` cheat hash.

**Why different**: no existing game is melee combat; camera is a 3/4 follow (not FP/topdown/
chase/side); only control overlap with any game is ghosthunt's WASD+click, and the art (bright
readable stone crypt, gold/teal palette) is nothing like foggy horror.

**Mistakes avoided (from LESSONS.md)**: one data source per fact (LV object, HUD reads only it);
every mode transition written in setMode (the menu-override bug was caught and fixed by shots);
hazards telegraphed (skeleton windup flash, golem slam glow + hint, bat dive purple flash,
spawn circles scale in); pooled everything (particles/trails/decals/bolts/floats, zero per-frame
alloc); debug hooks `#lvlN/#win/#lose` + DBG evals (found the click-attack bug, the endless
`s is not defined` crash and the missing boss bar all in single shots); camera verified in shots
(near wall lowered to 0.9 so it never blocks the player).

## What is built
- Full skeleton: menu -> level select (stars/locks/best gold) -> play -> win/lose panels.
- 7 enemy AIs: hopping slimes, diving bats, windup-lunge skeletons, kiting archers with pooled
  arrows, telegraph-charge knights, Slime King (summons + boss bar), Golem (shockwave rings).
- VFX: sword arc trails, hit sparks + white flash + knockback + 45 ms hit-stop + camera shake,
  goo puffs + floor splat decals + "+gold" float text, dash dust, portal shimmer + win burst,
  torch flicker point-light on the player, bloom, soft-shadow ACES scene, RoomEnvironment metal
  glints, WebAudio sfx for every action (swing/hit/kill/coin/hurt/dash/telegraph/portal/win/lose).
- Endless mode past depth 8 with hp/speed scaling.

## Still weak
- Difficulty curve is arithmetic, not human-playtested; dash i-frames (0.3 s) may be too generous.
- Sword trail was verified by rendering, not by feel at 60 fps — the 0.28 s arc may be too brief.
- No pause key, no gamepad, no touch controls; sound untested by ear (headless).
- Enemies have no pathfinding: a pillar can fully block a kiter for a second (separation + nudge
  keep it from being fatal, but it can look dumb).
- Rooms are rectangles with pillars; doorways/stairs would sell "descending" more.
