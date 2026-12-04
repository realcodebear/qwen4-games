# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 6 — camera, scale and game feel (this round)

Briefed as **bugs, controls, camera and game feel: it must feel responsive and
satisfying in the first 10 seconds**. I played it with `shot.mjs` (menu, whistle,
driving, drifting, boosting, teetering, KO, spectating, round 3 of cup 3, round 5
of cup 5, score attack, close cam, pause, win panel) and looked at every PNG.

**The 10 worst problems, and what I did**

1. **Your own car could sit half off the screen.** The camera fitted only the lip
   ring at a fixed FOV, then leaned, kicked the FOV, lagged the look target and
   shook — so in one shot the player was teetering, half cut off by the left edge,
   with the "climb back" prompt telling them to hold a key on a car they could
   barely see. The camera is now a **fit-everything solver**: it measures a ring at
   the *hanging* radius (R + 1.3, where a teeter lives) plus every live car, at the
   FOV the camera is actually about to use, and converges in four passes.
2. **The fit was measured on one axis only.** The arena at a pitch is an ellipse in
   a 16:9 frame, so a single `max(|x|,|y|)` goal left the toys tiny. The solver now
   measures the axes separately (X 0.985 / Y 0.935) and the toys came up ~20%.
3. **The camera barely leaned** (±0.14 R), so the fight always happened in a
   corner while the middle of the frame was empty sea. Lean is now ±0.34 R (±0.5 R
   when spectating) — safe because the solver guarantees containment.
4. **The toys were too small to read.** `CAR_R` 1.18 → 1.34 and `VIS` 1.12 → 1.27,
   and every cup's radii cut ~10% (playset 11.6 → 10.4, sudden death 8.4 → 7.6,
   score attack 10.2 → 9.2). The floor is now ~6 car widths across and the googly
   eyes, the role kits and the chevrons all read at a glance.
5. **Everything happened too fast for a smaller floor.** Top speed 8.9 → 8.0,
   boost 15.6 → 13.6, accel 15.5 → 14.5, so a crossing is still ~2 s but you can
   react to the lip.
6. **Going over the edge gave you no time to react.** The teeter window is
   0.85 → 1.15 s, the first teeter now triggers a 0.42 s **slow-mo dip**, a red
   ring pulse and a one-off "hold a drive key to climb back on" hint (guarded to
   `state === 'play'` so it no longer shouts on the menu).
7. **The floor was a blank cream disc that never changed.** Added a **battle
   decal layer**: a second 1024² canvas composited under the danger stripe,
   stamped by impacts (impact ring + tyre scratches), drifts, lip scrapes, hop
   landings and boost scorch marks, cleared each round and repainted at most 8×/s.
   The plate now carries the record of the fight. Panel colours deepened
   (`#ffd79a` → `#ffc266`, guide rings 0.42 → 0.62 alpha) so the sunburst reads.
8. **Speed was invisible.** Added a masked conic **speed-streak overlay** that
   fades in above 5.4 m/s, brightens on a boost and rotates with speed.
9. **Every hit whited the car out.** `hitFlash` emissive was 0.55 — the toy lost
   its colour exactly when you needed to see it. Now 0.26 warm.
10. **The AI stations drifted into a pile**, so the round (and the menu) opened
    with four toys in one heap. Idle stations now hold a 3.6-unit personal bubble.
    The menu also uses the new fit solver (no more clipped arena), shows the
    **YOU pennant** so you know which toy is yours, and its view offset was
    reduced to 0.17 so the platform stays whole.

Also: the close camera (C) was a nose-to-bumper close-up with the YOU tag hidden
behind the HUD cards — it is now a medium shot aimed 2.7 units high. `SPLASH!`
pop-ups moved up so they no longer sit on the "you're out" chip.

Re-tested clean: **no console errors** on menu / play / KO / spectate / score
attack / pause / close cam / cups 1-5 / win panel, **60 fps** throughout.

## Still weak (honest list for round 7)

- **A new player still gets knocked out early.** Round 1 is survivable but a
  scripted "hold W" driver is in the sea inside 5 s. The AI warm-up is 3 s and
  the AI still opens by shoving. Round 1 of cup 1 probably wants a longer,
  gentler ramp and a visible 3-2-1-GO countdown instead of a single banner.
- **The camera fit is now correct but not *cinematic***: it pulls back whenever a
  toy is at the lip, so the floor visibly breathes in and out during a fight.
  It should smooth the distance (and maybe bias the lean by who is attacking).
- **Pop-ups still collide with the HUD** in the top band on a KO (KO! + banner +
  toast). The separation box only accounts for other pops.
- **No music bed**, and the engine hum is the only continuous sound. Nothing has
  been checked by ear.
- **The AI still has one tactic** (line up centre-side, shove outward); the
  personal bubble helps the opening but personalities differ only by error and
  boost frequency.
- **Score attack is still unbalanced by measurement** (60 s, 3 lives).
- **Power-ups still do not make you plan a route.**
- **No touch / gamepad input**, no difficulty options, no way to jump to round 3
  of a cup you are stuck on.
- **Bloom is still nearly invisible**; the sea is still quiet (no crowd reaction
  to a KO beyond the existing cheer ramp).
- **The `#end`/`#lose` QA hashes fake the KO counters**, so the panels show 0
  knockouts — cosmetic in QA only, but it hides real end-panel bugs.

## Older rounds (summary)

- **Round 5** — speed/steering retuned for playability, "YOU" pennant, softer
  danger vignette, max two pop-ups, teeter moved clear of the coping, AI idle
  stations, hit-power thresholds that actually score, "you're out" chip +
  spectate camera, score/KO rows on the end panels, camera fitted closer.
- **Round 4** — climbable teeter lip (EDGE!/SCRAPE!/clutch save), SCORE ATTACK
  mode with lives + respawn, score/combo/KO points and bests, four tellable toys.
- **Round 3** — beach ball, launch pads, real ballistic Y, SHIELD/NITRO/GOO
  crates, cup 5 MAYHEM PIER, sudden death, KO tally, AI edge-braking rewrite.
- **Round 2** — full art pass: sky/sea/clouds, ink outlines, googly eyes, printed
  floor with a live danger stripe, key/fill/rim lighting, sticker HUD, pop-up
  avoidance, bloom + grade, measured `fitDistance()` camera.
- **Round 1** — camera fitted to the action; sea/crowd/toys; drift, pause, camera
  toggle, clutch save; AI targeting rewrite; cups with stars, unlocks and a save.
- **Original build** — arcade car physics with grip/drift/mass/impulse collisions
  and an aggressor bonus, three AI personalities, power-ups, hazards, a shrinking
  crumbling arena with instanced debris, comic BONK pop-ups, Web Audio only.
