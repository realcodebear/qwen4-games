# IRON HORSE — train-top heist (marathon 16)

## Pitch
You are a bandit rider sprinting the tops of a freight train tearing through a canyon.
**Hook (first 10 seconds):** you are *on* a moving train — the world streams past the rails,
the steam loco ahead belches smoke, loot bags glow on the decks and a bandit is already
walking towards you. W/Space/Shift/click in the first five seconds and you are already
dodging, jumping and punching.
**Core loop:** one run = one level (1–3 min). Run the consist at train speed, weave across
the cars, jump water tanks and broken gaps, slide under low pipes, punch or stomp bandits,
collect the loot quota, reach the green gate at the end. 3 hearts. Dust wall behind you eats
anyone who dawdles. Stars for finishing / quota / no damage. Best score + stars per run in
localStorage, run N+1 unlocks when run N has a star, `#all` opens everything.
**Difficulty curve:** 1 flat+crate → 2 tanks → 3 pipes+gaps → 4 bandits → 5 wind gusts →
6 dusk lanterns (night lighting) → 7 narrow cars → 8 night storm, fastest, most of everything.
**Why it is different:** no existing game is a *vehicle the player runs across*; the genre
(platform-runner brawler on a moving train), the controls (pace/strafe/jump/slide/punch),
the camera (low 3/4 chase looking *down the length of the train*) and the art (painted
desert-western canyon, rusty iron, lantern dusk) all differ from harvest/hayrun/neon (driving),
dive/powder (falling/snowboarding), kaiju (ground rampage), ghosthunt (FPS), sandcastle (TD).
**Mistakes it avoids (the 8 I wrote down before coding):**
1. *Camera crops / void / clips geometry* — the camera is fixed-offset from the player and
   above the tallest obstacle (1.7 m), so nothing can occlude it; the playfield fills the frame
   because the train runs corner-to-corner, not as a slab in the middle.
2. *Square untextured particles / wrong attribute names / bursts inside the near plane* —
   one shared soft radial canvas texture for both point systems, attributes named
   `aColor/aSize/aAlpha`, and `gl_PointSize` clamped to 120 px.
3. *Emissive/bloom blowout* — no post-processing at all; emissive stays ≤1.3 and the sun disc
   is a sprite at 0.75 opacity, so nothing turns into a white blob.
4. *Two counters for one fact* — loot is `S.loot` only (the HUD, the panel and the star rule
   all read it); `S.got` was deleted rather than mirrored.
5. *Unwritten state transitions* — `setMode()` is the only place that shows/hides screens and
   every transition goes through it (`startLevel` ends with `setMode('play')`), and the menu
   renders a live cinematic of the train instead of an empty void.
6. *Difficulty tuned by arithmetic with no forgiveness* — 1.9 s invulnerability after every hit,
   a bandit stun+shove so one bandit cannot chain-hit, respawn on the nearest solid car, and
   every hazard has a bright telegraph (yellow chevrons before tanks, a glowing green bar under
   pipes) so deaths read as fair.
7. *No juice* — every action has particles + sound + shake + hit-stop + a floating score popup:
   punch/spark burst, BONK pop, stomp bounce, landing dust, slide sparks, hurt flash + red burst,
   gold-bar flash, confetti-ish spark burst on win.
8. *Weak legibility* — the HUD is dark chips with bright text over a bright scene, hazards use a
   repeated yellow/black chevron + green language, the loot quota chip flips green with a hint
   line, and an edge arrow points at the next loot bag or the gate.

## What I built
Single file, ~1200 lines. Treadmill rig: the train and its cars are static in world space and
the player runs along +z, while every piece of scenery (boulders, mesas, cacti, lantern posts,
sleepers, wall/floor/bed textures) scrolls backwards — cheap, stable, and it reads as speed.
Cars stream in ahead and are culled behind; each car is one of 5 kinds built from shared
geometries (flat / tank / pipe / crate stack / short "break" with a 6 m gap you must jump) and
gets one of three deck skins so the wagons read as separate. Steam locomotive rides a fixed
62 m ahead of the player (correct for a train) with a smoke plume and ember particles.
Particles: two pooled Points systems (additive sparks + normal-blend dust/smoke, 520 each) with
a soft radial sprite. Web Audio: jump/land/punch/stomp/hit/loot/gold/fall/win/lose/ui/warn plus a
speed-driven filtered-noise wind bed. 8 levels, 3 stars, best scores, level select with locks,
start screen, win/lose panels, `#all`, `#lvlN`, `#win`, `#lose` hash routes and a `window.DBG`
(dump/bandit/ko/obs/win/give) that paid for itself repeatedly.

## Bugs this round (all found and fixed)
- `const wx = c.z0 + b.x` — added the car's **z** origin to a bandit's **lateral** x, so the punch
  hit test could never pass. Cost 20 minutes because the code "looked right". Lateral coordinates
  must never touch a z term.
- A decor record stored the *mesh* under a key the scroll loop treated as a *material*
  (`d.bed.map` undefined) → per-frame TypeError. Store both, named `bed` / `bedM`.
- I pasted the loco/smoke block into `updateIdle` instead of `update` (identical anchor lines in
  both) — the loco sat frozen behind the player. When two functions share anchor text, include a
  third unique line in the edit.
- Wall planes rotated `s*PI/2` had their normals pointing *out* of the canyon; one wall rendered
  unlit and ate 40% of the frame. `-s*PI/2` fixed it.
- A single directional light lights exactly one canyon wall; the other goes black. Added a warm
  (day) / cool (night) fill light that follows the player.
- Sandboxed Bash rejects any heredoc/one-liner containing quotes inside `{...}`, so the import
  map and all JS had to go in through the Edit tool with placeholders.

## Still weak (start the next round here)
- **Nobody has played it.** All eight levels are structurally verified (I teleported to every
  obstacle kind and confirmed the jump clears the tank and the takedown registers), but no level
  has been *finished* by a human, so the star thresholds, the loot quotas and the dust-wall
  pacing are guesses.
- **Bandits are dumb** — straight-line chase, no telegraph before they lunge, and they can walk
  off the far end of a car. A wind-up squash + a simple strafe-around would help.
- **The dust wall is invisible in practice** — it sits behind the camera most of the time, so the
  "you are being left behind" pressure is only felt as a HUD-less shove. It wants an on-screen
  rear-view cue or a rising rumble.
- **No pause, no gamepad, no touch.** Mobile is untested; the game is keyboard-first.
- **Audio has never been heard** (headless) — the wind bed level and the punch/stomp mix are set
  by node graph, not by ear.
- **No bloom / speed lines.** The sense of speed comes from scrolling scenery and wheel spin;
  a subtle radial streak pass at high pace would sell levels 7–8 more.
- **The canyon is procedurally identical on every run** (recycled decor). A per-level landmark
  (tunnel, trestle bridge, burning water tower) would make the runs memorable.
