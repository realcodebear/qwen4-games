# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. 11 foe kinds (crab, hermit, gull, shellback, sandworm,
tide jelly, reef medic, king crab, acid spitter, broodmother, sandhopper) attack your castle; you
place sand walls, bucket cannons, beachball mortars, shade parasols, sun ray lenses and crab traps.
Fixed self-framing orbit camera, **17 beaches** + an **Endless Tide** bonus mode, 5 bonus goals per
beach, 3-card tide gift draft, 2 tide powers.
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, draft, zoom, fitdbg, ...).

## Rounds before R15 (summary)
- **R00-R02** built: 6 towers, wall-blocking AI, predictive lobs, pooled particles/chunks/rings/
  floats/HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop; camera rig,
  ghost footprint, art direction (shader ocean, sand + bump, PMREM env, ACES, sky dome).
- **R03-R06** content + camera: shellback, sandworm, sun ray, crab trap, beaches 9-12, unlock curve,
  score/medals/GOLD, mission strip, ambience, real terrain, end screens, camera rewrite.
- **R07-R08** coast wobble, dunes, fog fix; tide jelly, reef medic, beaches 13-15, ENDLESS TIDE,
  instanced decor.
- **R09-R10** tide powers, 3-card gift draft (12 perks), wave escalation, king crab sting, camera
  refit, damage numbers, castle damage state; enemy models rebuilt into real crabs/worms/jellies.
- **R11** bug + feel: shared geometry cache, combat feedback, two-tone crabs, tighter separation,
  lighting contrast, build-spot pulses, SVG draft icons.
- **R12** ART DIRECTION: ocean shader rewritten, surf ribbons on the real coastline, islets/clouds
  deleted, lighting contrast pass, HUD legibility.
- **R13** three new foe models + AI (spitter goo, broodmother, sandhopper).
- **R14** FUN AND DEPTH: camera pitch 37→31°, dead foes put in waves, beaches 16/17, 5 bonus
  objectives with live HUD chips, king boss bar, streak as a shell multiplier, wave-clear punctuation.

## Round 15 — FULL PLAYTHROUGH POLISH
Camera fit rewritten around the real coastline (`fitDistance()` projects 40 sampled shore points into
an explicit NDC box), HUD toast column replacing world-space objective text, end-card identity lines
(`#endsub`/`#endhook`), objectives can no longer be won on a loss.

## Round 16 (this round) — BUGS, CONTROLS, CAMERA, GAME FEEL
### The 10 worst things seen at the start of the round (17 screenshots)
1. **Two fake victory toasts fired on frame one of every beach.** `checkObjectives()` toasts when an
   objective flips true; GOLD RUN (untouched) and BARELY SCRATCHED (never below 70%) are ALREADY true
   at t=0, so every level opened with "✓ GOLD RUN +300" and "✓ BARELY SCRATCHED +250", plus a ring,
   a screen flash, a shake and a star chime. It looked broken and it taught the player nothing.
2. **A fat red "invalid" range ring sat across the island** after placing a tower: the ghost and its
   range ring were drawn at the last mouse point forever, and right after a placement that point is
   invalid, so the biggest, ugliest graphic in the game was a stale artefact.
3. **The end card was a full-width cream curtain.** The island was squeezed into a sliver at the
   bottom, the win confetti spawned entirely behind the panel, and the buttons floated over sand.
4. **The title screen was eight lines of paragraph** over the island with a small PLAY button, no
   progress, and the castle hidden behind the button.
5. **Damage numbers were unreadable**: 19px pale cream digits with a soft shadow, all the same colour
   for every weapon, no pop — over sand they read as grey smudges.
6. **Nothing told you which burrow the wave would come from.** The holes only rumbled at level load;
   the spawn queue was rolled inside `startWave`, so the game literally did not know during the
   countdown.
7. **A rejected click was one small grey word** ("blocked") with a 0.05 shake — no answer at all for
   the most common mistake in a tower defense.
8. **The zoom range was .72-1.12** — turning the wheel changed almost nothing, and the focus drift
   (k=.30) slid the whole island sideways every time a wave walked in.
9. **Foes stacked into a blob** (separation radius x1.12, push .62) — six crabs read as one shape.
10. **A lost beach still printed "+300 pts"** next to every unearned goal row, and leaving the end
    card for the beach board left the island shoved sideways behind the grid.

### What changed
- **Objectives are silent until they are actually lost** (`resetObjectives` marks already-true goals
  as achieved with no fanfare). The HUD chip still shows them green; only a real drop-and-recover
  toasts. Zero false celebrations in the first second.
- **`ghostFresh` flag**: the ghost tower, footprint and range ring only draw after a real pointermove,
  and a placement clears it. No stale red arc, ever.
- **End screen is now a side panel** (`#end` is a left column: card over a row of buttons) and
  `updateEndCamera` slides the island to the right two thirds via a new **horizontal view offset**
  (`setViewOff(x,y)` — `setLift` is now `setViewOff(0,y)`). The defended castle, the crabs and the
  win confetti are all visible behind the panel. Card narrowed to 474 px, type rescaled to fit.
- **Title screen rebuilt as a poster**: title, ONE line of promise, three numbered step chips, a big
  pulsing PLAY, a progress line (stars / points / next beach, or the content counts on a fresh save)
  and one thin key line. Menu camera pushed the island down and right so the type owns the middle.
- **Damage numbers**: 22px/900 weight, 4.5px dark outline, a scale pop on spawn, and a colour per
  weapon (cannon cream, mortar orange, sun ray gold, trap green, tidal blue); big hits print 1.25x.
- **Wave telegraph**: the spawn plan is rolled when the build phase starts (`planFor()`/`makePlan()`,
  reused by `startWave` so it is truthful). Every hole the wave will use glows amber, brighter with
  more foes, then goes **red and rattles for the last 4 s** with rising ticks and the countdown pill
  turning hot (`.urgent`). Now you can choose where to wall.
- **Placement rejection has punctuation**: red ring + sand puff + shake .16 + a big "BLOCKED";
  not enough shells gets a gold ring and "NEED n".
- **Camera**: zoom range widened to .58-1.22 (a real 2x spread), focus drift halved to .16.
- **Separation** radius x1.3 and push 1.15 — packs spread instead of stacking.
- Loss card says "not earned" (dimmed) instead of promising points; the loop only runs the end camera
  while the end card is actually up, so the beach board is never framed wrong.
- Verified headless: menu, level board, build, four beaches of combat, draft, pause, win, lose,
  retry — **zero console errors**, 60 fps, 300-490 draw calls.

### Still weak (honest list for round 17)
- **Draw calls are still 300-490.** Nothing was instanced or merged this round; the foe/tower merge
  promise from R11/R12 is still unkept and is the biggest perf win left.
- **Tower silhouettes are still similar at a glance** (mortar vs bucket vs sun ray). No hats/flags/
  pennants were added this round — it is the clearest remaining readability win.
- **Jellies, medics and hoppers are still low-contrast** on pale sand; they need a darker rim or a
  stronger contact shadow, not a camera change.
- **The hint pill still sits dead centre over the island** during the build phase, and the level
  banner + sub pill still overlap the far shore.
- **No per-beach objectives** (the same 3-5 chips on every beach) and **no music change** with the
  fight — the ambience bed is static.
- **The end camera has no transition polish**: the panel pops in while the camera is still sliding.
- **No hover highlight on an existing tower** before you click it (only a cursor change), and no
  keyboard placement — clicking is the only way to build.
