# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (BULLSEYE = 3x, PERFECT = 2x, 5 perfect in a row = free OVERDRIVE), BURN for 2x,
ride AIR DASH pads, grab coins, dodge crows / storms / whirlwinds / drones / lasers / slam gates /
**drift mines**, thread **pulse gates** on the beat, bank **link pairs**, pop the chute and stick
the bullseye on the beacon pad.
**20 drops + SKY RUN + CHAIN. 7 biomes.** Every drop carries 2-3 live BONUS OBJECTIVES.
1-3 stars + S/A/B/C rank + medal, 4 suits, endless top-3 board, `#all` unlocks all.

## Round 19 — focus: fun/depth/juice. READABILITY AND THE NIGHT SKY.

### The 10 worst problems I saw (menu, select, 4 drops played with the follow bot, 12 frames)
1. **THE FRAME WAS BEING PAINTED OVER.** One gate fired a BULLSEYE float, a combo float and a
   duplicate "+points" echo, plus the 56 px OVERDRIVE banner and its subtitle pill — five text
   layers stacked across the middle of the frame, exactly on the hero and the next two gates.
2. **THE FLOAT AVOIDANCE RULE PUSHED FLOATS INTO THE ACTION.** Round 16 moved them DOWN 140 px if
   they landed in the top band — which is 40-50 % of the frame, i.e. still dead centre.
3. **"NIGHTFALL", THE FINAL DROP, WAS AN UNPLAYABLE BLACK VOID.** Ground multiply 0x5f6f88 under a
   1.15 sun ≈ 18 % brightness: from 1200 m up the world was black with no ground, no speed cue and
   no sky content. The warm `#grade` vignette then pushed the top of the frame to maroon.
4. **THERE IS NO NIGHT SKY.** No stars, no moon, anywhere. An empty gradient at night is not a
   biome, it is a loading screen.
5. **I NEVER SAW A DRIFT MINE — AND I FOUND OUT WHY.** `m.g.visible = distanceTo(camera) > 52`.
   The camera sits ~35 m behind the hero, so every mine within 17 m of the hero — i.e. every mine
   you are about to hit — was INVISIBLE. Three rounds of notes said "verify the mines"; the answer
   was one line of code.
6. **MINES WERE ALSO ABSENT IN WHOLE STRETCHES OF CORRIDOR.** Per-chunk count was
   `ceil(P.mines / ceil((b-a)/4))`, which rounds to ZERO on a wide chunk. Measured on Minefall:
   the nearest live mine was **416 m** below the player.
7. **MINE SWEEPS RAN ALONG THE LEG, NEVER ACROSS IT.** Round 18's own complaint ("nothing ever
   crosses the corridor") is still true: the sweep direction was random, so 3/4 of mines slid
   parallel to your fall line.
8. **THE OFF-LINE WARNING CHANGED EVERY TIME IT FIRED.** It is top-right, on top of the ALTITUDE
   caption — the two chips overlapped in every frame it was on screen.
9. **THE LEVEL SELECT WAS A WALL OF 9 px TEXT.** 22 cards at 104 px with a 10.5 px level name:
   the name (the only thing that says what a drop IS) was smaller than the footer.
10. **THE MOON WAS BEHIND THE LENS.** (Mine, added while fixing 4: the chase camera always looks
    toward +z, and I first parked the moon at -z. It never appeared once.)

### What I changed
- **A REAL NIGHT SKY.** `window.__stars`: 1100-point custom-shader starfield on the sky dome with
  per-star size/brightness and a slow twinkle (additive, depthTest off, renderOrder -998, rides the
  dome with the camera). `window.__moon`: a soft 300 m sprite on the **+z** side. Both fade in with
  a `night` factor per biome — **night = 1.0, dusk = 0.42, everything else 0** — so the day biomes
  are untouched. Animated from `tick()`.
- **NIGHT IS PLAYABLE NOW.** Moonlight is a reflecting surface, not the absence of light: sun
   1.15 -> 1.45 but tinted 0xa8bcf0, ground multiply 0x5f6f88 -> **0x7e93c2**, hemi 1.0, fog and
  ridges lifted. The final drop now shows fields, roads and ridges under a starfield.
- **PER-BIOME COLOUR GRADE.** `BIOMES[key].gIn/gOut/gOut2` feed the `#grade` vignette from
  `applyBiome()`. Night and dusk get a cool/violet grade, everything else keeps the round-17 warm
  one. The maroon top-of-frame is gone.
- **A HARD BUDGET OF THREE LIVE FLOATS.** `liveFloats[]`; the oldest is removed the instant a
  fourth arrives. The duplicate "+points" echo beside the hero is deleted, and the objective payout
  moved to 78 % width / 28 % height.
- **FLOATS NOW SLIDE OUT TO THE SIDES** (21 % / 79 % of the width, upper half) instead of dropping
  into the middle band.
- **THE BANNER IS 42 px AT 18.5 %** (was 56 px at 24 %) — still the loudest thing when it fires, but
  it now lives in the empty band between the objective chips and the action.
- **MINES ARE FIXED (5, 6, 7).** They always render and only shrink away inside 20 m of the lens so
  they stream past instead of popping; every chunk that asks for mines gets at least two; the sweep
  direction is now passed in from `genExtras` and is 75 % **perpendicular to the leg**, so a mine
  physically crosses the corridor. 86 % of anchors sit dead ON the line.
- **`__dbg().mines` / `.mineNear`** — mine telemetry, so the next round can MEASURE this instead of
  guessing. (It already paid off: it is how I found problem 6.)
- **THE OFF-LINE WARNING MOVED TO BOTTOM-CENTRE**, above the hint bar: clear of the altitude column,
  and next to the thing it is warning about.
- **LEVEL SELECT IS READABLE.** 112 px cards, 12.5 px names, 10 px tags, 11 px best-score line, card
  scaled .95. All 22 cards + title + star bar + suits + tip still fit 720 px (checked in headless).

### Still weak (start the next round here) — honest list
- **THE ICE BIOME IS STILL GREEN FIELDS** and I did not fix it. `ground` is a MULTIPLY, so no tint
  can whiten a green field texture. Needs a second additive snow sheet, a re-tinted field texture
  per biome, or `material.emissive` lifting. Same root cause as the storm biome reading grey-green.
- **A LARGE TRANSLUCENT GREY QUAD APPEARS ACROSS THE MIDDLE OF THE FRAME** on tall drops (very
  visible at 1900-2100 m on Minefall and Nightfall — straight edges radiating from the centre).
  I could not identify it in the time left. Candidates: the `#spd` screen-space speed warp
  (its strokes start at r = 0.52 * half-DIAGONAL, which IS on screen at diagonal angles, and its
  own comment says "the middle is always clear"), the macro variation sheet, or a cloud deck.
  **This is the single ugliest artefact in the game and it is in three of my review frames.**
- **THE NEXT GATE IS OFTEN CLIPPED BY THE BOTTOM EDGE** (Frost Reach frame: the target hoop is half
  off screen). The rig is 33 m back / 11 m up with a 12 m forward lean; the gates sit ~19-33 m below
  the hero. A slightly larger `lookZ` (12 -> 16) or a taller hero offset may fix it — untested, and
  the rig has been tuned for five rounds, so measure before touching it.
- **THE STORM BIOME IS MURKY** (grey-green mush). The dusk grade helped a little; the ground tint
  still cannot fight the field texture.
- **NO WIN/LOSE PANEL THIS ROUND.** The follow bot never reaches the pad inside the shot budget, so
  the result card, the medal and the star award are UNVERIFIED after my grade/banner/float edits.
  The end card shares `banner()` and `floatText()` with play, so it must be re-shot.
- **SKY RUN and CHAIN have never been seen end to end** with the star field, the mine changes or the
  new float budget.
- **NO TOUCH / NARROW-VIEWPORT PASS.** Handlers exist (touchstart/move/end) but nobody has used them.
- **NO AUDIO VERIFICATION, EVER (19 rounds).** Headless Chrome cannot prove a sound plays.
- **THE DIFFICULTY CURVE IS STILL UNPROVEN.** 20 drops exist; four have been played. Levels 2-9 and
  11-15 have not been seen since round 17. Objective thresholds and the LINK window (3.4 s) are
  still guesses.
- **THE MENU KEY ART IS STILL ABSTRACT** and shows none of the 2024 content (mines, pulse, link).
- **60 fps IS UNPROVEN** with the starfield added (1100 points, one draw call — should be free).
  `F` toggles the readout.

### Rounds 1-18, still true
- `shock()` is camera-facing and must NOT be used for anything on the ground (use `dustRing`).
- Keep `window.__dbg()` and `window.__go(i)` — the follow bot needs `nscr`, `pad`, `chute`, `ended`.
- There are two `.float` CSS rules historically; the SECOND one wins (round 17 replaced the second).
- The OFF-LINE warning must stay driven by the aim point and must not fire before the 1.6 s grace.
- The level cards need `#lvcards .lv` nth-child rules, not hard-coded pixels.
- Round 16 pacing is the baseline: fall x1.42, gate every 1.25 s, lateral 34 m/s.
- The `for(const L of LEVELS)` scaling loop at the end of the LEVELS block runs on EVERY level:
  new fields must be added there too.
- Bloom is intentionally OFF (a sunlit cartoon sky is already above the bloom threshold).
