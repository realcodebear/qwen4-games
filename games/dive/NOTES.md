# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (BULLSEYE = 3x, PERFECT = 2x, 5 perfect in a row = free OVERDRIVE), BURN for 2x,
ride AIR DASH pads, grab coins, dodge crows / storms / whirlwinds / drones / lasers / slam gates /
drift mines, thread PULSE gates on the beat, bank LINK pairs, pop the chute and stick the
bullseye on the beacon pad.
**20 drops + SKY RUN + CHAIN. 7 biomes.** Every drop carries 2-3 live BONUS OBJECTIVES.
1-3 stars + S/A/B/C rank + medal, 4 suits, endless top-3 board, `#all` unlocks all.

## Round 21 — focus: BUGS, CONTROLS, CAMERA, GAME FEEL.

### Verified with shot.mjs (17 frames, zero console errors in every run)
Menu, level select, drops 1 and 5 start-to-finish, the chute phase, the LANDED cinematic and the
WIN card. Every frame below was photographed and read.

### The 10 worst problems I saw, and what I did
1. **HIGH DESERT AND AMBER VALE WERE GREEN PASTURE.** `ground` is a MULTIPLY, so no tint can turn
   grass into sand — the identical hole round 20 fixed for Frost Reach, left open in three more
   biomes. **Fixed:** `dry` gets `gEm:0xeac88c/.56` and `autumn` `0xd8a25e/.34`, so High Desert is
   finally SAND. This is the most obvious "the game is broken" thing in the whole build.
2. **THE LANDING PAD WAS CLIPPED BY THE BOTTOM EDGE THROUGH THE WHOLE FINALE.** Rounds 12, 15, 16
   and 20 each hand-tuned the chute look-down and every one shipped with half the target off
   screen, because the pad's screen angle depends on altitude + crosswind + lens — three moving
   numbers. **Fixed by maths, not taste:** the chute pitch is now SOLVED every frame so the pad
   sits at a fixed 44 % of the way from centre to the bottom edge, whatever the altitude. The whole
   pad, the reticle and the hero are in frame from 200 m down to the grass, and the pitch eases as
   you descend (it reads as a cameraman tracking the landing).
3. **NO AIM CURSOR.** The entire control scheme is "point at the gate and fly at it" and the only
   instrument was the OS arrow plus a dim pip projected in 3D. **Fixed:** a real screen-space
   crosshair that tracks the mouse, hides the OS cursor while playing, and snaps mint + grows when
   the pointer is over the next gate. Controls are legible in the first second now.
4. **"THE UNIDENTIFIED DARK BLOB" IS NOT A BUG — IT IS A TREE.** Four rounds of notes carried a
   dark ellipse near every pad. It is a `broad` broadleaf instance (icosahedron, HSL lightness
   .27) seen from above: a flat dark smudge. **Fixed separately:** the real dark blob that DID
   exist was `gShadow`, which stayed visible to 300 m with a 0.14 opacity floor — a grey ellipse on
   the fields with no hero above it. It now dies by 62 m.
5. **THE MOUNTAINS WERE TORN PAPER.** Two causes, both measured: the crest profile carried a
   per-vertex `rr()*.09` white-noise term (a 108 m sawtooth on a 27 km ring) and the ranges were
   one flat hue foot-to-crest. **Fixed:** noise removed, two smooth high-frequency terms added, and
   a per-vertex SNOW CAP above 70 % of crest height (stored in `userData.sn` so `applyBiome`'s
   re-bake does not erase it, and scaled by a per-biome `cold` factor so a desert does not get
   arctic peaks).
6. **THE RANGES WERE A WALL, NOT A HORIZON.** 1620 m at 8.2 km is a 5-degree wedge eating the top
   third of every frame. **Fixed:** 1290 m / 960 m — 1.5-2 degrees above the horizon line.
7. **THE MILKY BAND / "SMALL PLANET" LOOK.** Fog far at `near+4200` saturated into a flat pale
   sheet whose iso-distance contour read as the rim of a dome across the middle of every tall
   frame. I first pushed far OUT to 9.5 km — that made it WORSE (a bigger, cleaner dome). **Fixed
   by pulling it back in:** near = alt*.85, far = near+2800, so the haze is a tight band hugging
   the horizon instead of a sheet over the plain.
8. **FLOATS PRINTED ON TOP OF EACH OTHER AND ON THE ALTITUDE METER.** The side slot was
   0.79*width, which is exactly where the altitude column lives ("BULLSEYE! +1,200 x2" over
   "71 m"), and two floats pushed into the same slot overlapped into unreadable mush. **Fixed:**
   the safe box excludes the right instrument column, and a float landing within 46 px of one
   already live is stacked below it.
9. **THE HERO WAS THE LEAST LEGIBLE THING ON SCREEN.** 45 px teal capsule, no readable face or
   arms, for the 90 seconds you play him. **Fixed:** PSC 2.6 -> 3.05.
10. **WHITE POPCORN ON THE MEADOW.** 20 wisp puffs at 30-70 m off the line littered every frame
    with cotton wool sitting on the fields. **Fixed:** 13 puffs, smaller, 46-92 m out. Sky zenith
    lightened (the menu read as dusk) and the banner moved up out of the hero's space.

### What is still weak — honest list, start the next round here
- **THE CHUTE STILL READS AS A BEACH UMBRELLA.** A pink/white lathe dome with a visible white hoop
  under it. It is the last 6 seconds of every run and it looks like a prop, not a canopy. Real fix:
  gores (segmented panels with alternating tint), a skirt that flares, and lines from the risers to
  the hero's hands — the risers are currently not drawn at all.
- **THE GATE HOOPS ARE FLAT PAINTED RINGS.** A 0.075-radius torus reads as an ellipse drawn on the
  ground, not something you fly THROUGH. Thicker tube + a visible inner lip + a slight tilt would
  do most of it. This is the biggest remaining "does this look like a game" gap.
- **THE GROUNDS STILL READ AS A WATERCOLOUR MAP AT RANGE.** The field texture is 2048 px over
  24 km (11.7 m/texel) so it is blurry up close and blobby from 900 m. Round 21's fog fix made it
  worse in the middle distance because there is no longer haze to hide it.
- **THE FINALE CAMERA IS NOW CORRECT BUT STATIC.** The solved pitch is right; there is no pull-back
  or roll on touchdown, so the last 2 s are a fixed shot.
- **NO TOUCH / NARROW-VIEWPORT PASS.** The crosshair is mouse-only; touch has no cursor at all.
- **THE DIFFICULTY CURVE IS STILL UNPROVEN.** This round I played drops 1 and 5 only. Objective
  thresholds and the 3.4 s LINK window are still guesses.
- **SKY RUN and CHAIN have never been seen end to end** since the rig change.
- **NO AUDIO VERIFICATION, EVER (21 rounds).** Headless Chrome cannot prove a sound plays.
- **THE LEVEL-SELECT STARS ARE STILL PALE GREY** on a white card (open since round 19).
- **THE MENU KEY ART IS STILL ABSTRACT** and shows none of the 2024 content (mines, pulse, link).
- **THE WEATHER LAYER IS UNTESTED IN SKY RUN** (endless, storm biome, more hazards alive).

### Rounds 1-20, still true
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
  Use `emissive`/`emissiveIntensity` (B.gEm/gEmI) when a biome needs to get BRIGHTER — and give
  every biome that needs a different ground COLOUR one, or it stays green (round 21's bug 1).
- Weather is `B.weather:'rain'|'snow'`, wired in applyBiome -> setWeather -> updateWeather(dt,_fall).
- `B.cold` (new, round 21) scales the ridge snow caps per biome; default is derived from the key.
- shot.mjs gotcha: pass the hash ON THE PAGE PATH (`games/dive/index.html#all`).
- shot.mjs gotcha: `follow:` only starts steering in mode 'play'; use `eval:window.__go(0)` first.
