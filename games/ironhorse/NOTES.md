# IRON HORSE — train-top heist (marathon 16)

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level
(1-3 min): weave across the cars, jump tanks and broken gaps, slide under pipes, punch or
stomp bandits, hit the loot quota, reach the green gate. 3 hearts, 3 stars, best score in
localStorage, level select, `#all` / `#lvlN` / `#win` / `#lose` hash routes, `window.DBG`.

## Architecture (unchanged, still works)
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
5 car kinds (flat/tank/pipe/crate/break) x 3 deck skins, streamed 230 m ahead, culled behind.
Two pooled Points particle systems (additive sparks + normal dust), Web Audio sfx + a
speed-driven wind bed, fixed-offset chase camera.

## ROUND 1 — bugs, controls, camera, game feel

### The 10 worst problems I found by playing (screenshots) and what I did
1. **The camera was off-centre and far too low.** Constant `-2.3` x offset, y 5.4, look z +11.
   The player sat left of frame and the deck ate the bottom half. -> Removed the offset,
   y 4.05, z -6.7, look z +13, tighter lerps. The rider is now dead centre with clear sight
   40 m down the consist.
2. **`camera.rotation.z += ...S.vx...` — `S.vx` does not exist.** NaN rotation matrix = the
   whole scene rendered as flat fog colour (I lost 15 min to a blank tan screen). Now `P.vx`,
   and it doubles as a strafe roll.
3. **The player model blinked out of existence** for the first 1.2 s (invuln flicker at 18 Hz).
   You could not see your own character in the opening seconds. -> Always visible; invuln is
   now a pulsing red aura sprite.
4. **Walking sideways off the deck was the main way to die.** A 600 ms `D` tap = "FELL OFF".
   -> The deck now has a curb (`|x| <= halfW-0.1`) with a bump + shake. Falls only come from
   broken gaps and shoves, which reads as fair.
5. **The dust wall was pure fiction.** `rearZ` grew at 0.855x train speed so it could never
   catch you unless you held `S`, and it always sat behind the camera. -> Replaced with a
   `rearGap` that only closes when you brake and opens when you sprint (so `W` now has a real
   job), plus a red edge veil, a top warning bar, a DUST CLOSING chip, rumble shake and dust
   particles thrown forward past the camera.
6. **It did not look like a train.** A bare plank walkway on a 13 m sand-coloured embankment
   that read as desert ground. -> 7.6 m dark ballast, a deep dark underframe + solebar per
   car, bright edge trim, and thin handrails with posts along both sides. Now unmistakably
   rolling stock.
7. **No sense of speed.** -> 90-line additive speed streaks pooled around the camera, intensity
   scaled by level speed and boosted while sprinting; FOV widens with pace; sprint adds roll.
8. **Loot was invisible from a distance** (small yellow spheres). -> Bigger bags with a knot
   and band, brighter halo, and a warm light shaft on each so the route is legible 40 m out.
9. **The canyon was two flat brown slabs** and the sun was a blown-out white blob filling the
   frame. -> New stratified wall texture (dark base to sunlit crest), sun shrunk to a 46 px
   warm disc moved out of the play corridor.
10. **Unfair / unreadable hazards.** Crate colliders spanned almost the whole deck while the
    visible stack was only on one side; bandits chased in a straight line with no warning;
    `Esc` dumped you to the menu and lost the run. -> Crate collider hugs the visible stack
    with a hazard chevron marking the safe lane; brighter crate wood; bandits now crouch and
    glow for 0.42 s before lunging; `Esc`/`P` opens a real pause screen; night levels got more
    fill/rim light so the far wall is not pure black.

Also: jump buffer + coyote time, variable jump, squash/stretch on jump/land/air, lateral
inertia (0.05 s attack / 0.1 s release), input cleared on restart, `window.__dbg()` for the
shot tool's autopilot, start-screen text rewritten to explain sprint-vs-dust.

### Verified with shot.mjs
Zero console errors on `#lvl3 #lvl4 #lvl6 #lvl8 #win #lose #all` and plain start.
Screenshots cover start screen, first seconds, sprint, strafe, jump, slide, brake, dust
warning, pause, night levels, win panel and lose panel.

### Still weak (next round starts here)
- **Nobody has finished a level with a keyboard.** The autopilot only punches, so it dies in
  ~12 s; obstacle spacing, loot quotas and star thresholds are still arithmetic, not playtest.
- **No human-tuned difficulty.** Level 1 may still be too sparse (flat/flat/crate only) and
  levels 7-8 may be impossible; the dust pacing (38 m start, 0.55 factor) is a guess.
- **Bands have no group behaviour** — each winds up independently, so two bandits can chain
  you. No "dodge" reward and no reason to punch instead of jumping over.
- **No touch/gamepad input.** Keyboard only, untested on mobile.
- **Audio has never been heard.** Mix set by node graph, not by ear.
- **The canyon is still recycled decor** — no per-level landmark (tunnel, trestle, burning
  water tower) to make runs memorable.
- **The loco is a fixed 62 m ahead** and never interacts; a moment where it slows for a
  signal or you have to cross a coupling would add a lot.
- **Popups can spawn behind the player** and overlap the HUD; no clamping.
- **No bloom / chromatic edge** — night levels would benefit from a very light bloom pass.
