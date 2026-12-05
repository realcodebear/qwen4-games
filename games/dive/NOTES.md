# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (BULLSEYE = 3x, PERFECT = 2x, 5 perfect in a row = free OVERDRIVE), BURN for 2x,
ride AIR DASH pads, grab coins, dodge crows / storms / whirlwinds / drones / lasers / slam gates /
drift mines, thread PULSE gates on the beat, bank LINK pairs, pop the chute and stick the
bullseye on the beacon pad.
**20 drops + SKY RUN + CHAIN. 7 biomes.** Every drop carries 2-3 live BONUS OBJECTIVES.
1-3 stars + S/A/B/C rank + medal, 4 suits, endless top-3 board, `#all` unlocks all.

## Round 20 — focus: FULL PLAYTHROUGH POLISH (menu -> win/lose -> restart, 60 fps, zero errors).

### What I verified with shot.mjs this round (18+ frames)
Menu, level select (`#all` removes every LOCKED tag — confirmed), the first 2 s of a drop,
gates 1-29 threaded by the follow bot, the chute phase, the LANDED banner + confetti, the WIN
card (stars / rank A / GOLD medal / objectives / RETRY / NEXT DROP / LEVELS), the MISS-BUDGET
fail card, and 60 fps on the F readout on two biomes. **Zero console errors in every run.**

### The 10 worst problems I saw, and what I did
1. **THE CORRIDOR WAS 49 METRES DEEP — the rig could not see three gates.** Pure geometry: 11 m
   up, 33 m back, 19 deg look-down, 37 deg half-lens => the bottom of the lens was 56 deg below
   horizontal, and a gate straight under the hero is only 33 m out, so the deepest visible point
   was 33*tan(56) = 49 m. The FIRST GATE OF EVERY DROP (70 m down) was never on screen at all:
   the first two seconds of the game were empty sky, and every later gate popped in half-clipped
   at the bottom edge. **Fixed:** 12.5 m up / 36 m back / 25 deg look-down = 62 deg to the bottom
   edge = 68 m of corridor. Three gates now read as a line receding away from the hero, and the
   horizon only drops 6 deg so the sky keeps the top third. This is the single biggest change of
   the round — every frame got better.
2. **THE LANDING PAD WAS HALF OFF THE BOTTOM EDGE FOR THE WHOLE FINALE.** At 46 m the chute rig
   looked 29 deg down and the target sat below the lens. **Fixed:** the chute rig tips 7 deg
   further (lookY 1 -> -6, lookZ 15 -> 12); the whole pad is now in the bottom third with the hero
   clear of the top HUD.
3. **FROST REACH WAS STILL GREEN FARMLAND** (open since round 18, root cause known: `ground` is a
   MULTIPLY, so no tint can whiten it). **Fixed with an EMISSIVE sheet**: `B.gEm/gEmI` add light
   instead of multiplying, so the field art still shows through but it now sits UNDER SNOW.
   Frost Reach (drops 11/15/17) finally reads as snow.
4. **THE STORM BIOME WAS GREY-GREEN MUSH WITH NOTHING IN THE AIR.** A storm has no identity
   without weather. **Fixed:** a new pooled WEATHER layer (900 Points, one draw call, no per-frame
   allocation, rides the camera) — RAIN for the four storm drops, SNOW for ice, both fade in per
   biome and double as a speed cue. Storm sky deepened to a cold navy, ground tint slate-blue plus
   a grey emissive so the green fields stop showing through.
5. **THE FAIL CINEMATIC WAS A 250 px CLOSE-UP OF THE HERO'S BACK, CLIPPED.** The results rig
   lerped horizontally at 9/s while the vertical axis tracked at 16/s, so after a mid-air fail the
   lens arrived ~8 m away instead of 27 m. **Fixed:** horizontal arrival now matches the vertical
   (18/s); win and fail share one framing.
6. **THE JET PACK STAYED LIT THROUGH THE CRASH AND ON THE RESULTS CARD** — a burning cone out of a
   kid lying face-down in the grass. updatePlay does not run once the drop is over, so the flame
   froze mid-burn. **Fixed:** switched off in `endLevel()` where it can actually take effect.
7. **FOUR LAYERS OF TEXT ON THE HERO.** Round 19's budget of three live floats still allowed
   bullseye + combo + objective + banner at once (I photographed it). **Fixed:** TWO, hard.
8. **THE DUSK MOON IS A BLOWN-OUT WHITE BLOB** over the altitude column on Golden Hour drops.
   Not fixed — see below.
9. **A SMALL DARK BLOB SITS ON THE GROUND NEXT TO EVERY LANDING PAD** (same world position in
   every level-1 frame; a prop, not a shadow). Not fixed.
10. **A LONG STRAIGHT WHITE BAR APPEARS ACROSS THE SKY** on storm drops (Eye of Storm frame).
    Not identified. It is the only remaining piece of the old "grey quad" complaint.

### What is still weak — honest list, start the next round here
- **THE AIM MAPPING MOVED WITH THE RIG.** The mouse ray is cast onto the plane at the next gate's
  altitude, so a deeper look-down means the same screen position now means a CLOSER target. I did
  not re-measure it. Symptom to watch: with the pointer parked at screen centre the kid flies
  FORWARD past the gate line and burns the miss budget (that is exactly what a static test does).
  A real player points AT the gate and the follow bot threads 24/34, so the game is playable —
  but if dropping the first three gates feels wrong, the fix is in the `ayp` plane, not the rig.
- **THE DUSK MOON BLOB** (problem 8). It is a 300 m additive sprite at 0.46 opacity plus the sky
  shader's own sun in the same corner. Needs to be smaller, dimmer, or moved off +z high.
- **THE UNIDENTIFIED WHITE BAR** (problem 10) and the **dark blob by the pad** (problem 9).
- **THE PALE HAZE BAND IS STILL THE UGLIEST THING IN A TALL FRAME.** Fog near tracks altitude
  (alt*1.05) so the ground under you is crisp, but everything past ~1 km is one pale sheet, and
  the ridge ranges read as flat paper wedges from 1800 m up. Aerial perspective is better than it
  has ever been but it is not solved.
- **THE LEVEL SELECT STARS ARE INVISIBLE** — three pale grey stars on a white card. They need to
  be filled gold/outline, not grey/grey.
- **THE MENU KEY ART IS STILL ABSTRACT** and shows none of the 2024 content (mines, pulse, link).
- **THE DIFFICULTY CURVE IS STILL UNPROVEN.** 20 drops exist; this round I played 1, 4, 7, 8, 11,
  19. Objective thresholds and the 3.4 s LINK window are still guesses.
- **SKY RUN and CHAIN have never been seen end to end** since the rig change.
- **NO TOUCH / NARROW-VIEWPORT PASS.** Handlers exist; nobody has used them.
- **NO AUDIO VERIFICATION, EVER (20 rounds).** Headless Chrome cannot prove a sound plays.
- **THE WEATHER LAYER IS NEW AND UNTESTED FOR PERF UNDER LOAD.** It is one draw call and 900
  points, and I measured 60 fps on storm and ice, but it has not been seen in SKY RUN (endless,
  storm biome, more hazards alive at once).

### Rounds 1-19, still true
- `shock()` is camera-facing and must NOT be used for anything on the ground (use `dustRing`).
- Keep `window.__dbg()` and `window.__go(i)` — the follow bot needs `nscr`, `pad`, `chute`, `ended`.
- There are two `.float` CSS rules historically; the SECOND one wins.
- The OFF-LINE warning must stay driven by the aim point and must not fire before the 1.6 s grace.
- The level cards need `#lvcards .lv` nth-child rules, not hard-coded pixels.
- Round 16 pacing is the baseline: fall x1.42, gate every 1.25 s, lateral 34 m/s.
- The `for(const L of LEVELS)` scaling loop at the end of the LEVELS block runs on EVERY level:
  new fields must be added there too.
- Bloom is intentionally OFF (a sunlit cartoon sky is already above the bloom threshold).
- `ground.material.color` is a MULTIPLY: it can only darken/tint, never whiten or desaturate.
  Use `emissive`/`emissiveIntensity` (B.gEm/gEmI) when a biome needs to get BRIGHTER.
- Weather is `B.weather:'rain'|'snow'`, wired in applyBiome -> setWeather -> updateWeather(dt,_fall).
- shot.mjs gotcha: pass the hash ON THE PAGE PATH (`games/dive/index.html#all`) — `URLHASH` and a
  separate `#all` argument both break the action list.
