# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**TWENTY-THREE** paper-cut canyons PLUS an endless mode, **THE DRIFT** — a stream of short
**LEGS** (~620 m) that each pay a clear bonus. Fly the stone, ride the thermals, scoop embers,
thread the golden gates, dodge windmills / fire vents / wisps / crows / kiln fireballs / dust devils
/ cinder rain / THE BACKDRAFT / THE ARC / THE CRUSH / THE CINDER HOUND / THE MAW, grab the caged
lanterns, and light the beacon. **Three BOUNTIES per canyon** = the stars, a letter rank (D→S, shown
LIVE in the HUD), a best score per canyon, 6 balloon skins, endless best-distance record.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO.
Test line: `node shot.mjs games/balloon/index.html 3 "eval:[window.__eb.startLevel(0,false)]" wait:2500`

## Old rounds, condensed
- **R1-R6** — unplayable demo -> a real game: flight model, camera, menus, juice, HUD, skins; then
  content (geysers, mills, gates, wisps), a beat-based course generator, instanced buttes.
- **R7 / R12 / R17 — art direction**: stone fBm + butte textures, the balloon rebuilt (lathe profile,
  gores, crown, cables, burner), the light rig, instanced mesas, a lit cloud deck, UI recut from
  fired clay, bloom + a custom grade pass, ink outlines on lethal stone.
- **R8 / R13 / R18 — content**: crows, kilns, dust devils, cinder rain, lantern charms, THE BACKDRAFT,
  THE ARC, THE CRUSH; twenty canyons in all.
- **R9-R11, R15, R16 — readability and feel**: readable rings, `#floorshade`, one HUD panel, key-cap
  control row, a four-ember opening comb, ember magnetism, cast shadow, risk-pays shaving.
- **R14 — depth**: three named bounties per canyon that tick off live and become the stars, badges on
  the level-select card, chain milestones, slow-mo catch.
- **R19 — ENDLESS DRIFT**: streamed legs, distance banked into `P.legOff`, per-leg escalation.
- **R20 / R21 — playthrough polish**: screen-space camera anchor, burner moved into the open gap,
  PULL UP demoted, scoring re-balanced, tutorial dies on first burn, level select rebuilt.
- **R22 — art direction**: real `scene.fog`, bare snags, floor ripples, a near boulder field, the
  burner rewritten as an fbm fire shader, a fresnel rim, one instrument dock.
- **R23 — two new predators**: THE CINDER HOUND (perch -> AIM -> CHARGE -> SPENT) and THE MAW (a
  gravity well with an inward particle stream and ON-THE-EDGE score), canyons 21-23, eight new beats.
- **R24 — FUN AND DEPTH**: the live RANK ladder chip, drift legs cut 1150 -> 620 m, leg clears now
  pay a bonus + a heart every third leg, per-theme `STONE_BASE` rock, the MAW hum + edge bleed.
- **R25 — the world stops being one colour**: `groundTexture` rebuilt from the theme's own ground/
  grass, near-valley falloff 0.44 -> 0.62 in the theme's own hill colour, the HOUND given a silhouette
  (halo moved behind, hot trailing wing edge), the MAW turned into paper-cut black with an occluding
  membrane, a ribbed `lanternTexture`, a toast QUEUE (max 3, bad news jumps it), a labelled CHAIN dock,
  141 lines of dead legacy layouts deleted.

---

## Round 26 (this round) — THE CORE VERB WAS INVISIBLE: bugs, HUD lies and the burner

### The 10 worst problems found this round (from 13 screenshots)
1. **THE BURNER — THE ONE KEY THAT IS THE WHOLE GAME — RENDERED AS AN 8-PIXEL WHITE HAIRLINE.**
   Measured, not guessed: the plume cone ran from y -4.47 to -0.97 in balloon space, but the opaque
   basket occupies -3.85..-2.99 and the envelope starts at -2.22, so the only visible fire was the
   0.13-unit TIP poking out BELOW the basket. Twenty-two rounds of "make the burner bigger" were all
   tuning a mesh the balloon itself was eating. Holding SPACE produced no flame at all.
2. **THE CHAIN DOCK WAS LYING.** `elCombo.firstElementChild` is the LABEL, so the multiplier was
   written over the word CHAIN (a tiny "x5" above the bar) while the big number underneath stayed
   frozen at "x2" for the entire run. The R25 label fix and the value were the same element.
3. **THE ENVELOPE NEVER REACTED TO THE BURNER.** The biggest surface the player owns was completely
   dead while burning; nothing but that hairline told you the burner was working.
4. **THE TOAST WAS THE LEAST READABLE THING ON SCREEN.** "THREE BOUNTIES · BANK THEM ALL FOR 3 STARS"
   rendered as dim grey type on a 52%-opacity plate directly over lit cloud — the mission statement
   was the one message you could not read.
5. **SCORE POPS STILL COLLIDED INTO ONE SMUDGE** ("+3 x54 x4"): the clash box was 13% x 6.5% and the
   field allowed three live pops, so a three-ember flurry printed as overlapping text on the balloon.
6. **THE BALLOON HAD NO THROAT.** Basket rim at -2.99, skirt bottom at -2.73: a 0.26-unit gap, so the
   cables were invisible and there was nowhere for fire to live. The model read as a ball on a stick.
7. **`BASKET_DROP` WAS WRONG BY 0.56 UNITS** — the collision plane sat above the drawn basket, so the
   wicker sank into the valley floor before the game said you had hit it.
8. **"NOT FLOWN YET — START HERE" WAS PRINTED ON ALL TWENTY-THREE CARDS**, because every unplayed card
   is "not flown yet". Three rounds of notes had asked for this and it was a one-line bug.
9. **THE FLOATING "AMBER COLUMN" SLABS STILL HANG IN THE SKY** in the drift (R25's #1 complaint) —
   pale, flat-topped, disconnected from the ground, the brightest object in the frame.
10. **THE GOLDEN GATES STILL HAVE NO DEPTH CUE** and no visible "you threaded it" beat: the balloon
    passes in front of a flat ring and the counter ticks a second later with nothing to look at.

### What changed
- **THE BURNER IS FIXED AT THE GEOMETRY LEVEL.** (a) The three fire cones now render at renderOrder 8
  with the depth buffer kept, so they draw AFTER the balloon but the wicker stays a solid silhouette
  in front of them; only the soft halo floats free of depth. (b) Re-proportioned — wider (main cone
  r 0.78 -> 1.06, sheath 1.52), shorter, rooted at the burner box instead of floating in the
  envelope. (c) The basket moved down 0.8 units, the cables lengthened to match and `BASKET_DROP`
  went 4.25 -> 5.15, so there is a real open throat for the fire AND the collision plane now matches
  the drawn basket. Verified on screenshot: the burner is now an orange plume with a white core, a
  rising ember stream and a warm wash on the rock — the loudest thing on screen, as it should be.
- **A FIRE-LIGHT POOL ON THE FLOOR.** New additive `firePool` quad under the balloon, scaled by the
  height above the valley: the closer the ground, the hotter the rock under you. Free altitude
  information that is not a HUD number.
- **THE ENVELOPE NOW GLOWS FROM INSIDE.** The gore print is reused as `emissiveMap` and the emissive
  ramps with thrust, so the fabric warms while you burn. Kept deliberately low (0.06 + lift*0.24) —
  anything more washes the gore print out to pale yellow through the grade pass. The invulnerability
  blink rides on top of it.
- **THE CHAIN DOCK IS HONEST.** The label keeps the word CHAIN, the multiplier drives `#combvn` and
  pops 1.5x on every increment.
- **THE TOAST IS A REAL PLAQUE** — 88% opaque plate, brighter border, inner warm bounce, good/bad
  variants pushed to 92%. Every message is now readable over cloud.
- **POPS CAN NO LONGER PILE UP** — two live maximum, clash box widened to 19% x 8.5% with a 9.5% lift.
- **THE LEVEL SELECT SAYS ONE THING ONCE** — only the next unflown canyon carries the call to action;
  the rest show their tip or their lock reason.

### Still weak — start the next round here
- **THE BASKET IS STILL SWALLOWED BY ITS OWN GLOW.** The halo and the fire pool sit exactly where the
  wicker is, so at 2.5 s you cannot see the basket at all. Either drop the halo another 0.05 or move
  the burner assembly forward in z so the basket keeps a lit rim. This is the last thing between the
  balloon and looking right.
- **THE ENVELOPE GLOW TINTS THE GORES PALE YELLOW-GREEN** at high thrust through the shoulder +
  saturation stage of the grade pass. It wants a red-only emissive ramp or a hue-preserving limiter.
- **THE DRIFT'S AMBER COLUMNS ARE STILL BROKEN GEOMETRY** (owed since R25, unfixed): pale slabs with
  hard flat tops hanging in the sky, disconnected from the ground. Ugliest thing in the game.
- **THE GOLDEN GATES ARE STILL FLAT CIRCLES** with no plane, no inner wall and no thread beat.
- **CROWS ARE STILL UNREADABLE SMUDGES** against dark rock.
- **THE FIRST DRIFT LEG STILL COSTS A HEART** inside the first 10 s, and canyon 1 also loses a heart
  by 9 s of doing nothing — the grace window is 5 s and the assist does not cover the tutorial floor.
- **THE MAW HAS STILL NEVER BEEN SEEN IN A SCREENSHOT** (canyon 22 has not been flown since R24).
- **THE ENDLESS CARD ON LEVEL SELECT IS STILL A FULL-HEIGHT EMPTY PANEL** and there is still no scroll
  affordance for 23 cards; skins are still a text counter, not swatches.
- **STILL OWED FROM R22**: a sky with a sun disc and soft cloud decks, mid-distance stone detail, and
  the backdraft's flat leading edge.
- **THE HOUND STILL ONLY EVER CHARGES HEAD-ON.** A diagonal or two-pass charge would make the dodge a
  decision instead of a reflex.
