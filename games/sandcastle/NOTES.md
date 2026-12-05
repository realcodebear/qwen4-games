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

### What changed (short form)
Objectives silent until actually lost (no frame-one fake toasts); `ghostFresh` kills the stale red
range ring; the end screen became a **left side panel** with a horizontal view offset so the
defended island and confetti stay visible; the title became a poster (promise + 3 step chips +
progress); damage numbers got 22px/900 weight, a dark outline and a colour per weapon; the wave
spawn plan is rolled at build time so the burrows **telegraph** in amber then rattle red for the
last 4 s; rejected placements get a ring + puff + "BLOCKED" / "NEED n"; zoom range widened to
.58-1.22 and focus drift halved; foe separation radius x1.3 / push 1.15.

## Round 17 (this round) — ART DIRECTION PASS: WATER, LIGHT, COMPOSITION
### The 10 worst things seen at the start of the round (14 screenshots)
1. **The sea was fog, not water.** Wide `pow(x,3)` swell bands plus whitecaps at a 0.86 threshold
   and 0.42 strength painted huge soft white clouds over the whole mid-distance ocean. With both
   surf ribbons hidden the streaks were still there — they were in the sea shader itself.
2. **The beach was a cookie dropped in milk.** The sea plane sat 86% opaque right over the sand, so
   the terrain's hand-painted wet-sand band, trough and swash film were all 86% hidden. The coast
   read as a hard cream cut with no surf, especially on the near shore.
3. **The title screen key line was unreadable mush** — one `<p>` of inline `<kbd>` tags with nbsp
   separators overflowed and the chips collided ("Elick place · select").
4. **The menu island was cropped**: camera at d=29 with a 250 px lift cut the beach in half at the
   bottom of the frame and hid the castle behind the PLAY button.
5. **The whole frame was one value.** Pale cyan water, cream sand, white castle, pale HUD — no warm
   light, no cool shadow, no grade. It read as a tech demo, not a game.
6. **The six towers were interchangeable blobs.** At gameplay zoom a bucket cannon, a mortar and a
   sun ray are three small blue/beige shapes; nothing distinguished them from across the island.
7. **Nothing was grounded.** Towers and foes had no contact shadow, so they looked pasted onto the
   sand (only the castle had one).
8. **The end camera cut the celebration off.** d=35 pushed the island past the bottom and right
   edges, so the win confetti fell outside the frame.
9. **The hint pill sat dead centre of the island** during the build phase, right over the castle.
10. **The surf ribbon tiles were 30 world units wide**, so the "lace" was a ring of 1.5-metre white
    clouds instead of foam.

### What changed
- **Sea shader retuned** (the single biggest visual win): deeper, more saturated depth ramp (bright
  aqua shelf → reef line → deep blue horizon), swell reduced to narrow high-exponent crest *lines*
  instead of soft bands, whitecaps raised to a 0.955 threshold on 2.4x noise and cut to specks.
- **Torn surf edge**: the breakers now have a hard wet front cut by two octaves of angular noise
  plus a lacy landward tail, and the permanent waterline lace got a second noise octave. The wash
  film was narrowed from 1.9 to 1.05 so it stopped milking the lagoon.
- **The water fades out over the dry sand** (`alpha = smoothstep(-1.5,0.55,sh)`) so the painted
  wet-sand band, trough and swash are finally visible; the coast reads as a beach again.
- **Surf ribbons rebuilt**: 420 small dense lace speckles instead of 170 fat blobs, 24-30 tiles
  around the coast instead of 4, wider and fully opaque inner band.
- **Global CSS grade** (`#grade`, soft-light warm top-left / cool deep-blue bottom-right) plus a
  rewritten vignette: warm key light, cool shadow, unified palette, zero render cost.
- **Tower identity pennants**: every tower now carries a painted triangular pennant at its own
  height and colour (blue bucket, red mortar, gold sun ray, orange trap, pink parasol, tan wall)
  on a waving pole, so you can read the board at a glance.
- **Contact shadow discs** under every tower (soft radial, 0.30 alpha) so nothing floats.
- **Menu rebuilt as a real poster**: type anchored to the top with a soft bottom scrim, key hints
  are now seven self-contained glass pills in a wrapping row, camera pulled back to d=34 / -152 px
  so the whole island and the castle sit unobstructed in the bottom half.
- **End camera pulled back to d=43** — the defended island, the surf and the confetti all fit.
- **Hint pill moved** to just above the build bar over the empty near sand.
- Verified headless: menu, beach board, build, real click-to-place flow, pause/resume, combat,
  win — **zero console errors**, 60 fps, 179-311 draw calls.

### Still weak (honest list for round 18)
- **Draw calls 180-310 but nothing is instanced.** The foe/tower merge is still unkept since R11.
- **The sand is still one flat tan value** with a repeating 52x speckle. It needs large-scale
  colour breaks (shell hash, seaweed litter, darker damp patches) and stronger dune shading; the
  beach reads as a smooth pancake at gameplay zoom.
- **The near shore still has weak surf** — the far side reads well, the bottom edge is a soft
  gradient. The ribbon may need to ride the terrain further inland, or a second foam ring.
- **Foes have no contact shadow and jellies/medics/hoppers are still low-contrast** on pale sand.
- **Damage numbers still read grey in shots** despite the R16 stroke — verify the stroke actually
  paints in Chrome before trusting it; consider a solid dark plate behind the digits.
- **Build-spot rings are flat cyan circles** that look debug-ish on the sand; they want a soft
  sand-coloured pad with a glowing rim instead.
- **Draft card icons are still generic emoji-in-a-circle** (cup / plus / %), not perk art.
- **No per-beach objectives**, no music change with the fight, and the end-card panel pops in while
  the camera is still sliding.
- **No hover highlight on an existing tower** and no keyboard placement.
