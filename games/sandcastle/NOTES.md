# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. 11 foe kinds (crab, hermit, gull, shellback, sandworm,
tide jelly, reef medic, king crab, acid spitter, broodmother, sandhopper) attack your castle; you
place sand walls, bucket cannons, beachball mortars, shade parasols, sun ray lenses and crab traps.
Fixed self-framing orbit camera, **17 beaches** + an **Endless Tide** bonus mode, 5 bonus goals per
beach, 3-card tide gift draft, 2 tide powers.
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, beam, sx, setel, surf, draft,
  power, ring, rings, zoom, proj, why, fitdbg).

## Rounds before R14 (summary)
- **R00-R02** built: 6 towers, wall-blocking AI, predictive lobs, pooled particles/chunks/rings/
  floats/HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop; camera rig,
  ghost footprint, art direction (shader ocean, sand + bump, PMREM env, ACES, sky dome).
- **R03-R06** content + camera: shellback, sandworm, sun ray, crab trap, beaches 9-12, unlock curve,
  score/medals/GOLD, mission strip, ambience, real terrain, end screens, camera rewrite.
- **R07-R08** coast wobble, dunes, fog fix; tide jelly, reef medic, beaches 13-15, ENDLESS TIDE,
  instanced decor.
- **R09-R10** tide powers, 3-card gift draft (12 perks), wave escalation, king crab sting, camera
  refit, damage numbers, castle damage state; enemy models rebuilt into real crabs/worms/jellies.
- **R11** bug + feel: shared geometry cache, lifted rings, combat feedback, two-tone crabs, tighter
  separation, lighting contrast, build-spot pulses, SVG draft icons.
- **R12** ART DIRECTION: ocean shader rewritten, surf ribbons on the real coastline, islets/clouds
  deleted, lighting contrast pass, HUD legibility.
- **R13** three new foe models + AI (spitter goo, broodmother, sandhopper).
- **R14** FUN AND DEPTH: camera pitch 37→31°, all three dead foes put in waves, beaches 16/17,
  5 bonus objectives with live HUD chips, king boss bar, streak as a shell multiplier, wave-clear
  punctuation, HUD de-collision, level board rescaled, save loader pads instead of discarding.

## Round 15 (this round) — FULL PLAYTHROUGH POLISH
### The 10 worst things at the start of the round (18 screenshots: menu, levels, build, 4 fights,
### draft, win, lose, pause, beach 5 and beach 13)
1. **The frame was 40% empty ocean.** The camera fitted a *guessed ellipse* (14.6 x 12.6/9.4) with
   a far-shore limit at NDC y=.56 and a near limit at -.60. Measured with `DBG.fitdbg()` the beach
   only ever spanned NDC x ±.57 (790 px of 1280) while the vertical box was the binding constraint
   — i.e. R14's "the width binds now" was simply not true. Every foe and tower was smaller than it
   needed to be.
2. **Objective rewards were 3-D world text thrown over the castle** ("IRON SAND +250", "+30% shells")
   landing straight across the beach-name banner and the wave hint as huge half-transparent letters.
   Unreadable and it looked like a bug.
3. **The streak was announced twice at once**: the "STREAK x5" chip in the corner and a giant
   "STREAK x5!" banner in the middle, saying the same thing.
4. **A lost beach still ticked "BARELY SCRATCHED"** — `minHP` was only updated inside
   `damageCastle`, so the forced/late-loss path awarded a goal on a 0% castle.
5. **The end card never said which beach you held.** "BEACH HELD!" with no name, no medal state, no
   "what is next", no best score on a loss. It was an anonymous cream rectangle.
6. **The lose card repeated itself** ("BEACH 2 · TWIN DUNES" over "BEACH 2 of 17") and awarded the
   same 5 goal rows as a win with nothing earned.
7. **The GOLD SANDBOX badge was printed twice** on the win card (medal-style pill and a bonus pill).
8. **The near shore ran under the build cards** while the far shore and both side corners were empty
   water — the framing gave the UI room it did not need and the gameplay room it did.
9. **Foes read as small red specks** in the old framing; at beach 13 the jellies were nearly
   invisible against pale sand (only fixed indirectly, by the camera change, see "still weak").
10. **Draw calls ~500 with four enemies on screen** and no visible reason: the scene was never
    re-audited after R14 added two beaches, the goal chips and the boss bar.

### What changed
- **Camera fit rewritten around the real coastline.** `fitDistance()` now projects 40 points sampled
  from `coastR(a)-1.15` (the sand you can actually play on) into an explicit screen box
  (`FIT_SIDE .955 / FIT_TOP .56 / FIT_BOT -.80`, chosen against the 52 px view lift and the build
  bar), and the shadowed `const lo` bug inside the binary search is gone (16 iterations). The beach
  now spans ~69% of the width instead of 56%, the bottom surf crops under the cards instead of
  wasting a fifth of the frame, and every crab reads ~1.25x bigger. Verified with `DBG.fitdbg()`
  (extents now [-.61,.56] x [-.80,.56], i.e. the box binds on all four sides).
- **New HUD toast column** (`#toasts`, glass pills under the mission strip, pooled to 3, auto-fade,
  `updateToasts(dt)` in the main loop, cleared on level start). Objective completions and streak
  milestones now print there: "✓ IRON SAND +250", "STREAK x10 · shells +90%". No more world text
  across the banner, and the streak chip keeps the count while the toast says what it is worth.
- **End card identity**: new `#endsub` + `#endhook` lines. Win = "BEACH 5 · THE KING ARRIVES
  [GOLD SANDBOX]" + "NEXT · 6 STORM FRONT — unlocks Sun Ray Lens"; loss = "BEACH 2 · TWIN DUNES
  [FAILED]" + "N crabs stopped · reached wave N of 17 beaches · best N pts". Endless gets its own
  sub-line with the record medal. Duplicate gold pill removed. (Watch out: `.lock` is already the
  padlock-icon class — the hook uses `.hookt`.)
- **Objectives can no longer be won on a loss**: `loseLevel()` zeroes `minHP`.
- Verified with 18 headless shots across menu → level select → build → 4 beaches of combat →
  draft → pause → win → lose: **zero console errors**, 60 fps, 260-470 draw calls.

### Still weak (honest list for round 16)
- **The end card is still a big cream rectangle** and the end camera parks the island in the bottom
  sliver. It should be a side panel over the island with the celebration visible, not a curtain.
- **The start screen is a wall of eight lines of text** with the key row floating over the island;
  the hierarchy is bad and the PLAY button is small. Nothing changed this round (ran out of time).
- **Draw calls are still ~400-500** with a handful of enemies. Nothing was instanced or merged this
  round; the foe merge promise from R11/R12 is still unkept and it is the biggest perf win left.
- **Jellies and hoppers are still low-contrast** on pale sand. The camera help is not a fix: they
  need a darker shell/rim colour or a ground contact shadow.
- **Foes clump**: at beach 13 six crabs stacked on one spot. The separation force is too weak under
  pressure from a wall.
- **No wave-start telegraph**: the burrows only rumble at level load. During the last 3 s of the
  build countdown nothing tells you *which* hole the wave is coming from.
- **Tower silhouettes are still similar** (mortar vs sun ray vs bucket at a glance); no hats/flags.
- **No music changes with the fight**; the ambience bed is static.
- **Objectives are global** (the same 3 chips on every beach); per-beach objectives would give each
  beach an identity.
- **The ghost footprint/range ring draws at a stale position** before the mouse has ever touched the
  sand (an orange arc on the build screen).
