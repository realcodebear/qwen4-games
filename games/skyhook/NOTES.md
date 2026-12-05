# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES with perfect releases, fill the SKY FLOW meter
for a x2 score, beat par for 3 stars. WASD move, SPACE jump, Q/E turn camera, P pause, M music.
collapse VOID WELLS, land on ICE SHELVES that have no grip, and survive skies that change the
RULES (gale, short rope, heavy sky, no glide). WASD move, SPACE jump, Q/E turn camera, P pause, M music.
**15 skies** (three named challenges each) + an ENDLESS "SKY RUN" that changes a rule every 400 m.

## Round history (compressed)
- **R0–R3**: 6 levels → pendulum rope → star saves / level select → art pass → pads, wisps,
  updrafts, drifting isles, ENDLESS mode.
- **R4–R5**: 10 sky palettes, camera rewrite, score/flow, web-audio music, landing prediction,
  the correct PERFECT rule (bottom of the swing, not the top).
- **R6–R7**: generated 7–14-isle S-curved courses; sky shader + shader sun + grade pass.
- **R8**: SKY GATES, STORM MINES, skies 11–12.
- **R9**: perf (island baking, ~800 → ~60 draw calls), SKY FLOW meter, gate pillars + edge
  arrow, mine telegraph, 3 named challenges per sky.
- **R10**: far-isle "mesa" rewrite, glow tune-down, rope/player readability, HUD declutter,
  a real pause card, score retune.
- **R11**: the hooked-camera rewrite (framing guarantee), the crumble NaN (black cones), the
  far-isle size fix, the sky-rescue reel-in, the establishing shot, the clock retune, HUD layout.
- **R12**: art direction — sky shader rewrite (one dark anchor + one hot anchor), lighting
  contrast, the player ink outline, neutral far stone, grass/HUD/menu skins, grade pass rewrite.

## R13 — NEW CONTENT: wells, ice, and skies that change the rules
### The 10 worst things I saw (shot.mjs, 14 shots over skies 1/12/13/14/15 + endless)
1. **THE WORLD READ TINY.** 9.4 m camera + 62° fov: isles were 30 px, the player 50 px, and 70 %
   of every frame was empty cloud. It looked like a diorama, not a place.
2. **SHOCK RINGS WERE 300 px BULLSEYES.** A 5 m ring at 8 m from the camera covered the whole
   swing frame; three fired together on a PERFECT + flow-max, so the most important frame in the
   game (the release) was the one you could not see.
3. **THE CLOUD SEA WAS BROWN SMOKE** on every warm sky — it took its colour from `uHor`, the sky's
   own horizon, so the bottom 60 % of the frame was mud with no lit tops.
4. **ISLAND KEELS WERE PURE BLACK CONES.** R12's light cut left the shadow side with no bounce.
5. **THE LAUNCH ISLE STILL OWNED THE BOTTOM THIRD** of the start frame (5.4 m plate, camera above
   it looking down) — the oldest unfixed note in the file.
6. **THE LEVEL-SELECT TITLE WAS CUT OFF** as soon as the card grid grew (15 cards > 720 px).
7. **DIFFICULTY WAS STILL "MORE TRAPS OF THE SAME KIND"** — 11 rounds of notes said no sky changed
   a rule. The single biggest content gap.
8. **NO NEW HAZARD SINCE R8.** Gates and mines were the whole vocabulary for 4 skies.
9. **TERRAIN NEVER CHANGED THE FEEL** — every isle was a grass plate you stopped on.
10. **THE HINT CHIP NEVER WENT AWAY** and buried the bottom of the frame all level.

### R13 — what I changed
- **NEW HAZARD: VOID WELLS (gravity wells).** A lightless core, a magenta accretion disc, orbiting
  shards, dust falling IN, and a faint wire sphere that shows the exact reach of the pull. Inside
  the radius you are pulled in (quadratic) plus a tangential swirl so you orbit instead of stick;
  the core grabs you for -5 s and a violent slingshot. The counterplay is the mine contract one
  mechanic later: a PERFECT release inside its field COLLAPSES it for +600 and a x0.3 flow fill.
  Placed 3 in VOID GARDEN, 1 in GLASS REEF, 2 in LAST LIGHT, and in the endless run past 165 m.
- **NEW TERRAIN: ICE SHELVES (isle type 3).** Pale cyan glass cap, frozen spires, a rime ring.
  Grip drops from 58 to 13 and friction from 10 to 0.35, so you keep the speed you landed with and
  slide off; ice spray when you skate. 3 in GLASS REEF, 1 in LAST LIGHT, random in endless.
- **NEW RULE MUTATORS (the big one).** Four that change the physics for a whole sky, printed on a
  violet HUD chip with a one-line explanation, badged on the level card, and repeated in the tip:
  **GALE** (+6.2 m/s² backwards, with streak particles), **NO GLIDE** (the fast-fall catch is
  removed), **SHORT ROPE** (hook reach 76 → 47 m), **HEAVY SKY** (gravity x1.20).
  Sky 13 VOID GARDEN = HEAVY + 3 wells; 14 GLASS REEF = SHORT ROPE + 3 ice shelves;
  15 LAST LIGHT = GALE + NO GLIDE + everything else.
- **THREE NEW SKIES + PALETTES** (12 → 15): VOID GARDEN (near-black sky, acid land, magenta void),
  GLASS REEF (bleached lagoon + coral horizon), LAST LIGHT (ember end-of-world).
- **ENDLESS SKY RUN now escalates by RULE, not just distance**: every 400 m one more mutator
  switches on and stays ("RULE CHANGE — GALE"), with a burst and a chime. Wells and ice join the
  generator as the sky turns meaner.
- **CAMERA/SCALE**: follow distance 9.4 → 7.8, side 2.3 → 1.9, fov 62 → 56, camera 3.5 → 3.0 m up
  aiming at +3.4 (so the horizon sits high and the isle stops eating the frame); launch isle
  5.4 → 4.2 m; the establishing pull-back 62 → 38 m so the player is not a 14 px speck.
- **SHOCK RINGS** capped at 1.6 m, thinner (0.945–1.0), opacity 0.42 → 0.30.
- **CLOUD SEA**: base no longer takes the horizon colour, lit tops are near-white with a sun hint,
  and the gap-to-band contrast is deeper. Clouds read as clouds now on every palette.
- **LIGHTS**: fill 0.40 → 0.62, rim 0.34 → 0.46 (keels are grey rock again, not black holes).
- **UI**: 15-card select screen compacted and top-anchored; the hint chip auto-hides after 6 s;
  the win panel reports wells collapsed.

## Verified with shot.mjs (zero console errors in every run)
Start · level select (#all, 15 cards + badges) · sky 1 intro + play + win · sky 13 VOID GARDEN
(HEAVY chip, well in frame) · sky 14 GLASS REEF (SHORT ROPE chip, gate pass) · sky 15 LAST LIGHT
(GALE + NO GLIDE chip) · endless SKY RUN at 542 m with the GALE rule change · win · lose.

## Still weak (honest — R14 starts here)
- **THE WELLS ARE NOT YET A REAL PUZZLE.** They sit off the racing line, so a good player never
  feels them; nothing forces you through one. Next: a sky where a well sits ON the line between
  two rings so the swing has to bend around it, and a challenge ("collapse every well").
- **ICE IS WEAK CONTENT.** Slipping reads as "I lost control" more than as a mechanic — no visual
  tell on the isle you are about to land on until you are on it, and no reward for skating.
  It needs a target: a long ice runway with orbs down the middle, or a slide-off-the-edge trap.
- **Only 4 mutators and 3 skies use them.** Skies 1–12 are still "more traps of the same kind".
  Half the campaign should get a rule twist, and there should be a mutator the player can EARN
  (e.g. "no-gate sky, double score").
- **The camera change is untested by hand** — 7.8 m / 56° may be too tight on a big swing arc;
  check a long hooked swing at speed before trusting it.
- **THE CLOUD SEA IS NOW A LITTLE FLAT GREY** on cool palettes (it lost its warm bounce).
- **Sound is still thin**: nothing new for the wells (a low sub-drone that swells as you get
  pulled in would sell them), and no music duck on the panels.
- **No touch controls**; aim assist is mouse-only.
- **The autopilot still 3-stars sky 1** and never touches a well or an ice isle, so it proves the
  courses are beatable but not that the new content is fun.
