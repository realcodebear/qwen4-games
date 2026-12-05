# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating islands to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES with perfect releases, beat par for 3 stars.
WASD move, SPACE jump, Q/E turn camera, P pause, M music. **12 skies** + an ENDLESS "SKY RUN".

## Round history (compressed)
- **R0–R2**: 6 levels → pendulum rope → star saves / level select → art direction pass.
- **R3**: content — launch pads, storm wisps, updrafts, drifting isles, ENDLESS mode.
- **R4**: 10 sky palettes, camera rewrite, score/flow systems, web-audio music, wisp ZAP.
- **R5**: playthrough-polish — the swing actually swings, landing prediction, correct PERFECT
  rule (bottom of the swing), rope visible, meta (suits/stars).
- **R6**: LOOK + LEVELS + CAMERA — atmosphere, 7–12-isle S-curved generated courses, calm camera.
- **R7**: ART DIRECTION — sky shader rewrite, shader-drawn sun, grade pass, new light rig,
  mesa scenery, HUD redesign.

## R8 — NEW CONTENT round. The 10 worst things I saw (shot.mjs, 12 screenshots)
1. **ENDLESS rendered against an empty sky.** The far-isle + parallax layers lived inline in
   `buildLevel`, and `startEndless()` calls `clearWorld()` directly. SKY RUN was a bare void.
2. **Only 3 verbs of content in 10 levels.** pads / wisps / updrafts / drift / crumble / wind —
   and after sky 6 every level was "the same six things, further apart". No new idea in 4 levels.
3. **Nothing to do but hold-and-release.** The optimal line is always "ring → ring → beacon".
   No route choice, no risk/reward, no reason to deviate.
4. **No enemy has counterplay you can learn.** Wisps can be zapped by a perfect release but
   nothing in the game ever tells you, and there is only one hazard family.
5. **Skies 1 and 4 are still brown/mauve monochrome** (the R7 note) — 90 % of the frame is one
   hue, so the new levels would have inherited the problem.
6. **The gate idea had no visual language** — first pass was a thin cyan window pane that read
   as glass, not as a thing you fly through.
7. **HUD had no objective for the new content** — a player could never tell what the cyan thing
   was or that it counted toward anything.
8. **Level 1 is still a 9-second tutorial** (autopilot wins in 8.6 s, 3 stars, 12.5 k).
9. **Win panel says nothing about route choices**, so a player who never sees a gate does not
   know they are missing content.
10. **Scenery was rebuilt every `buildLevel` call** (makeFarIsle + 6 shared geometries were
    declared inside the function), so each restart leaked and re-made the whole backdrop.

## R8 — what I changed (all of the above)
- **NEW MECHANIC — SKY GATES.** A yawed gate (two banded posts, a lintel beam, hanging light
  tails and an animated cyan curtain shader) dropped past a ring, pushed to the OUTSIDE of the
  curve. Fly through it: **+3 s, +300·combo score, a slingshot shove** down-course, chime,
  shock ring, cyan burst, curtain goes amber and dim. Crossing is a real segment/plane test in
  the gate's own frame, so it works on curved courses and at any speed. Clearing every gate on
  a course fires **GATE RUN +1000**. New HUD chip `◈ n/m` (hidden on courses with no gates).
- **NEW HAZARD — STORM MINES.** Spiked charges on the racing line: dark metal core, pulsing red
  eye, spinning halo, three orbiting shards, drifting bob. Touch = **blast, -5 s, big knockback,
  hit-stop, screen shake**. Counterplay: **a PERFECT release within 12 m detonates it safely for
  +400 "MINE CLEARED"** with its own sound, particles and toast.
- **TWO NEW SKIES (11 THUNDERHEAD, 12 AURORA RIFT)** with hand-tuned warm/cool palettes
  (electric-blue storm + amber sun; night-violet + mint + magenta) and generator configs that
  stack gates 3–4 and mines 4 on top of everything R7 already had (13/14 isles, 29 m gaps).
  NLVL 10 → 12; level select, saves, stars and skins all scale automatically.
- **ENDLESS NOW HAS A WORLD.** The scenery is a `SCENER(z0,z1,recycle)` builder both modes call,
  and in SKY RUN the far-isle and parallax layers **walk forward with the player** (recycled once
  they are well behind the camera), so the run is never an empty sky again. Gates appear every
  5th gap and mines appear past 130 m, and both are recycled with the rest of the world.
- **New sounds** (`SND.gate`, `SND.mine`, `SND.clear`), gates in the win panel, start-screen copy
  updated to teach both new mechanics in one line.

## Verified with shot.mjs (zero console errors in every run)
Start card · sky 1 autoplay to a 3-star win panel · sky 11 THUNDERHEAD (gates + HUD chip) ·
sky 12 AURORA RIFT (gates + mines on screen) · SKY RUN endless with scenery, gates and mines ·
level select showing all 12 skies.

## Still weak (honest — R9 starts here)
- **Gates are optional and easy to miss.** Nothing points at them: no marker, no off-screen
  arrow, no "GATE AHEAD" toast. A first-time player will fly the whole course and never know.
- **Mines are static.** They bob and drift but never threaten a swing you have already committed
  to; there is no telegraph before you are already inside the blast.
- **Skies 1 and 4 (and 2, 5) are still the muddy brown/olive palettes.** Only 3, 6, 7, 10, 11 and
  12 look good now. The old ones need the same warm/cool split pass I gave the new two.
- **Level 1 is still trivially short** (autopilot: 8.6 s). It needs 4 more isles and a first gate.
- **Island bodies still read as dark cones** from behind — the R7 keel note is untouched.
- **Player silhouette** is still a 20 px speck with no rim light against a bright sky.
- **No touch controls**, and aim assist is mouse-only.
- **Par times are still formula estimates** (`(n-1)*5.5+8`); the 3rd star is too easy.
- **No god rays / weather**, and the cloud sea below is still one flat wash.
