# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost, HUD shouts "STROKE x7", the next-side paddle button
glows so the rhythm is learnable in 2 strokes.
**Core loop:** 8 rivers, 60-120 s. Thread slalom gates (+150), grab current boosts (+40), near-miss
rocks (+25 CLOSE!), hop logs (+60 AIR), dodge rocks/whirlpools/banks (3 hull hearts), reach the
finish arch before the clock dies. 1-3 stars (3 = every gate, zero crashes), best score in
localStorage, next river unlocks, `#all` opens everything.
**Feel:** downstream-only travel — every mistake trades speed for safety. GET READY → GO! countdown
with slow ramp-in, boost pads punch FOV + cyan speed vignette, hit-stop + shake + red flash on hits.

## Structure (unchanged skeleton)
- `games/rapids/index.html` — one file, three r187 import map, no other libs.
- River = generated `ribbon()` (water strip + sand/grass/cliff banks), `riverX(z)` two-sine centreline.
- Water: MeshStandardMaterial + onBeforeCompile waves + canvas texture; hazards carry foam collars.
- Obstacles: rocks (foam collar), hop-able logs, whirlpools (pull + eat boost), current boosts,
  slalom gates (banners + orange buoys + pennants + lanterns at night/storm), start/finish arches.
- Weather per level: dawn/day/night(fireflies)/storm(rain)/sunset; fog density = difficulty knob.
- Pooled particles/rings/float-text; InstancedMesh decor; Web Audio SFX (swish, thud, chime, arpeggio).
- Screens: menu w/ live demo behind card -> level select w/ stars/locks/best -> play -> win/lose ->
  pause on P. `window.DBG` (st/start/tp/g1/w1/b1/near/kill/win/big/night/storm/sun) for testing.

## Round 1 (this round) — bugs, controls, camera, game feel
Found and fixed 10 problems (verified with shot.mjs, ~20 screenshots, zero console errors):
1. **Menu never showed** — boot `startLevel(demo)` hid the menu card; game booted into raw gameplay.
   Fixed: demo start no longer hides UI screens. (Was the single worst bug.)
2. **Start banner blocked the camera** — a red/white striped wall filled half the screen for the
   first second. Banner moved to z=-14 (behind the raft).
3. **Stroke rhythm invisible** — added bottom HUD: ◀ ▶ paddle buttons that glow on the side you
   should hit next (0.85 s window), flash on hit, plus a boost meter bar between them.
4. **Foam collars were underwater** — decals at y≈0.08 vs wave amplitude 0.19. Raised all water
   decals (rocks/logs/whirl/boost/rings/wake) to y≥0.22, cut wave amplitude, redrew texFoam as a
   bright collar ring. Hazards are now readable at distance.
5. **No progress/goal readout** — added top progress bar with raft dot + per-gate ticks that turn
   green/white on pass/miss, and a floating ▼ arrow over the next gate (screen-clamped).
6. **Abrupt start** — added GET READY (raft glides at 35 % flow) → GO! pop + free boost + chime.
7. **Static camera on bends** — camera x now blends raft with river centreline; look-ahead scales
   with speed (14 + spd*0.55 m); height grows with speed. Bends no longer throw the raft off-frame.
8. **Gates read as floating planks** — square flags → triangular pennants, added orange buoys at
   both gate posts, missGate now updates HUD + progress tick.
9. **Win/lose popped the panel instantly** — raft now decelerates to 22 % flow, panel delayed
   ~0.9 s so the crash/confetti beat lands first.
10. **Misc**: whirlpools animate at 30 m (were 12 m), hull could go negative after death
    (hurt() now requires state==='play'), added near-miss bonus (+25 CLOSE! with sparks) for
    threading rocks, boost speed vignette (#vig).

## Still weak (for next rounds)
- **Water is still a displaced standard material** — no refraction, no rock-reactive foam; bank
  vertex colours band slightly close-up. The single biggest visual upgrade left.
- **Rivers are one open channel per level** — no eddies, drops, side-channels or waterfalls; levels
  differ only by density/speed/weather. A "drop" mechanic (fall off a ledge, paddle to land flat)
  would add variety and tension.
- **Whirlpools are still soft danger** — they pull and eat boost but never capsize. A flip +
  mash-to-recover mini-mechanic would make them scary.
- **Difficulty curve untested by humans** — stroke window 0.85 s, boost decay 0.75 and level 6-8
  speeds are script-tuned; the rhythm UI should help but may still be too fast late-game.
- No music (SFX only), no touch controls (keyboard/mouse only; click = hop).
- Log hop window (y>0.75 over log) is tight and has no telegraph besides foam; a hop-timing
  indicator would help.
- Stars are gate/crash based only — no separate time medal.
