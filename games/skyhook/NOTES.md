# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES, collapse VOID WELLS, skate the ICE RUNWAYS,
time the ARC LANCES, detour for CHRONO SHARDS, and survive skies that change the RULES.
WASD move, SPACE jump, Q/E turn camera, P pause.
**18 skies** (three named challenges each) + an ENDLESS "SKY RUN" that changes a rule every 400 m.
Test hashes: `#all` unlocks every sky, `#lose` drops the clock, `#win` jumps to the win panel.

## Round history (compressed)
- **R0-R5**: 6 levels -> pendulum rope -> star saves / level select / skins -> art pass -> pads,
  wisps, updrafts, drifting isles, ENDLESS mode; camera rewrite, score/flow, web-audio music,
  landing prediction, the correct PERFECT rule (bottom of the swing).
- **R6-R8**: generated 9-14-isle S-curved courses; sky shader + shader sun; SKY GATES, STORM MINES.
- **R9-R10**: perf (~800 -> ~60 draw calls), SKY FLOW meter, gate pillars + edge arrow, mine
  telegraph, 3 named challenges per sky; far-isle "mesa" rewrite, HUD declutter.
- **R11-R12**: the hooked-camera rewrite, crumble NaN, sky-rescue reel-in, establishing shot,
  clock retune; then art direction — sky shader rewrite, lighting contrast, ink outline, grade.
- **R13-R14**: VOID WELLS, ICE SHELVES + ICE RUNWAYS, THE SKY LINE, cloud-deck rewrite, the first
  seven RULE MUTATORS, 6 new skies, endless escalation.
- **R15-R16**: beacon/gate de-white-walled, cloud sea as a floor, bead route, courses +30 %,
  HUD + start screen rebuilt; no dead clicks, chain system resurrected, scale +28 %, cape rebuilt.
- **R17**: THE LIGHT AND THE IMAGE — light rig restored, palette to stone, courier rebuilt
  (12 parts + riding light), cloud deck cooled, key-art start screen.
- **R18**: THE TEMPEST PACK — ARC LANCES (a TIMED hazard with a grounding counterplay),
  CHRONO SHARDS (+6 s off the line), skies 16-18, 3 more mutators, endless integration.
- **R19**: THE SCORE, THE CLOCK AND THE HUD — the clock finally bites (budget derived from the
  real path length), the chain became a draining live meter, a per-sky TARGET and an S/A/B/C
  rank on the win panel and the select card, float text pushed out of the aim corridor,
  a pooled screen flash, the level select named every sky, the lose panel names the target.

## R20 — FULL PLAYTHROUGH POLISH (the round the win button was broken)
### The 10 worst things I saw (start, select, sky 1 x4, sky 10, win, lose, endless)
1. **THE WIN PANEL CRASHED AND THE GAME NEVER ENDED.** `Math.round(S.score).replace(...)` — a
   number, not a string. Every single win threw a TypeError inside the 900 ms timeout, so
   `pSt` was half-built, `nextBtn` never got shown and `setMode('win')` never ran. The player
   finished a sky and was dumped back into a frozen level with the HUD still live. This was in
   the build for a full round and nobody had shot a win.
2. **THE RUN FROZE ON A BROKEN FRAME.** With no panel to cover it, the last image was whatever
   the camera happened to be doing: at the beacon it parked INSIDE the beam and the screen was
   a flat yellow slab. There was no end shot at all.
3. **THE BEACON BEAM WAS A WHITE WALL.** Its near-fade used per-vertex world distance on a
   70 m cylinder with ONE height segment, so the fade was interpolated across the whole shaft
   and never fired. Fly within 10 m of the goal and the right half of the frame went white.
4. **THE COURIER WAS A 40 px SPECK.** 7.8 m base distance at 54° FOV, plus a "keep the ring in
   frame" guarantee that could push the camera another 11 m back. You could not read the
   character, the rope or the swing — the three things the game is about.
5. **…AND THEN IT WAS DEAD CENTRE.** Pulling the camera in put the courier on top of the ring
   chain you were trying to read. The look point was level with him, so he sat on the horizon.
6. **EVERY SKY GATE WAS A WHITE PANE.** Additive curtain peaking at 0.31 alpha over a bright
   sunset, plus a full-plate glow sprite: an 8x8 m washed-out rectangle across the middle of
   the frame with the world invisible behind it.
7. **THE WHOLE IMAGE WAS MILKY.** Bloom threshold 0.86 caught the entire sunset sky, so every
   frame had a white veil and a halo around the courier. Nothing was hot, everything was grey.
8. **A HARD STRAIGHT LINE ACROSS EVERY FRAME.** The cloud deck swapped in over 0.09 of altitude
   — a razor edge at the horizon in every single shot of the game.
9. **THE SKY SELECT HAD A BRIGHT ISLE PARKED BEHIND SIX CARDS.** The scrim was thinned in R17
   and the vista's rock shone straight through the middle row; locked cards were unreadable.
10. **THE WIN PANEL TOLD YOU OFF AFTER A PERFECT RUN.** "3 stars unlocks the next suit — replay
    for the challenges you missed" printed on a 3-star, 3-tick S-rank clear.

### R20 — what I changed
- **THE CRASH IS GONE** (`fm()` for the score line) and verified end-to-end: `#win`, a full
  bot run of sky 1, sky 10 and endless all finish on a working panel with no console errors.
  The suit line now branches on the stars actually earned (DOM-checked, not on a closure var —
  the captured `st` was not what the panel showed, so the check reads the rendered stars).
- **THE END SHOT.** `S.over` now drives a slow orbit around the courier (or the lit beacon when
  you are on it), the HUD/gate arrow/reticle/crosshair fade out over 0.45 s and the panel lands
  on a moving image. No more frozen yellow slab.
- **THE CAMERA WAS REBUILT FOR READABILITY.** Base distance 7.8 -> 5.9 m, speed pull-back halved,
  FOV 54 -> 49°, and the framing guarantee capped at +3 m instead of +11 m. The look point lifts
  3.0 m above the courier and reaches 12 m down the course, so he sits in the bottom third and
  the next two rings sit in the upper middle. The player is ~120 px and the rope reads.
- **THE GATE IS A RIM NOW.** The curtain is near-transparent in the middle with a bright light
  frame on its edges; the full-plate glow sprite is off. You can see the isles through a gate.
- **THE BEACON BEAM FADES FOR REAL.** View-space Z instead of per-vertex world distance, fade
  window 7-34 m, peak alpha down a third.
- **BLOOM IS A HIGHLIGHT PASS** (0.34/0.62/0.86 -> 0.26/0.55/0.94, loop strength 0.30 -> 0.22)
  and the cloud deck blends over 0.26 of altitude instead of 0.09 — the horizon is a gradient.
- **SKY SELECT** got a blurred, darkened backdrop (`backdrop-filter` + a scrim darkest where the
  grid sits) so the vista is still there but never fights the cards.

## Verified with shot.mjs (zero console errors in every run)
Start screen · sky select (all 18 cards legible over the blurred vista) · sky 1 launch, mid-chain,
beacon approach, win panel (S rank, NEW BEST, PERFECT CLEAR line) · sky 10 THE FINAL ASCENT
(ice palette, gate see-through, courier readable) · `#win` on sky 16 · `#lose` panel · endless.

## Still weak (honest — R21 starts here)
- **THE WORLD IS STILL A FIELD OF IDENTICAL CONES.** Every isle is the same silhouette, the same
  stone, the same single cone-tree. Carried since R17 and still the single biggest art gap.
- **THE BOTTOM 60 % OF EVERY FRAME IS EMPTY CLOUD DECK.** Nothing in the near ground plane, no
  parallax, no foreground. The distant "mesa" isles are near-white paper scraps — they should be
  haze-tinted silhouettes.
- **THE HUD IS STILL 13 SLABS** and the TARGET chip prints `SCORE / TARGET` as a bare fraction
  with no bar, so it reads like a score, not a goal. The CROSSING bar duplicates the distance
  chip. R19 tidied the copy; nobody has cut a single element.
- **FLOAT TEXT STILL LANDS NEAR THE CENTRE.** The clamp is a fixed +150 px screen offset, which
  puts "PERFECT x8 +1440" right under the PAR chip whenever the event is central.
- **THE SUN IS A SOFT WHITE BLOB** with a hard-edged halo, and there is a visible vertical light
  shaft artifact beside it in several frames.
- **NO TOUCH CONTROLS** and the bot still never touches a well, a runway, an ice isle, a lance
  or a shard — R13/R14/R18 content remains unproven live.
- **SKY 1 IS STILL TUNED BY ARITHMETIC.** The bot clears it in 14 s of a 45 s budget; a human's
  first attempt has never been measured.
- **NO FPS COUNTER / NO PERF PROOF.** R10 claimed 60 fps; nothing in the last ten rounds has
  measured it with the new camera and orbit code running.
