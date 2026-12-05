# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (BULLSEYE = dead centre = 3x, PERFECT = 2x, 5 perfect in a row = free OVERDRIVE),
BURN the jet pack for 2x points, ride AIR DASH pads, grab coins, dodge crows / storms / whirlwinds /
drones / lasers / SLAM GATES, pop the chute, stick the bullseye on the beacon pad.
16 drops + SKY RUN + CHAIN. 6 BIOMES. Every drop also carries 2-3 live BONUS OBJECTIVES.
1-3 stars + S/A/B/C rank + GOLD/SILVER/BRONZE medal, 4 suits, endless top-3 leaderboard,
`#all` unlocks all (`#slam` also forces shutter gates).

## Round 14 — focus was FUN AND DEPTH. Six systems rewritten, plus the horizon fixed for real.

### The 10 worst things I could see this round (frames + code)
1. **EVERY COLUMN WAS THE SAME SCRIBBLE.** `genRings` was one random walk with a jitter on the
   heading. 16 drops of "a hoop, then another hoop somewhere". Nothing about the SHAPE changed.
2. **PERFECT WAS NOT A SKILL.** The bot pointed at the gate and scored **24 perfect out of 26 on
   drop 1**. The perfect zone was the inner 40 % with a .78 aim assist on top, at every level.
3. **ONE GOAL PER DROP.** "Thread N gates" plus a score line. Once you knew N there was nothing to
   aim at inside the run — no reason to play a drop twice.
4. **A 56 px HEADLINE ACROSS THE HORIZON EVERY FIVE GATES.** The COMBO ×N milestone banner sat at
   top 24 %, dead on the next two gates and the horizon. Loudest thing on screen, least useful.
5. **THE HORIZON WAS A PALE SMEAR.** `ridgeRing` used one low-frequency sine (a swell, no peaks)
   and the crest ramp stopped at 25 % of the ridge hue — so all three ranges were fog colour.
6. **THE GROUND ALIASED INTO HARD BLOCKS.** Fog ran to 3300 m on a 24000 m plane; on the warm
   biomes the field parcels read as broken texture (big orange squares + diagonal moire).
7. **THE DROP WAS 42 SECONDS.** Measured. The brief asks 1-3 minutes; 42 s is a coffee break.
8. **SCORES WERE RAW DIGIT STRINGS.** "94234" in the HUD, "GOLD 63.8k" / "GOLD 127.6k" on the
   level cards — unreadable and meaningless as a target.
9. **THE KID WAS A BROWN BLOB ON THE PAD.** High sun, Lambert, no bounce on the camera-facing side.
10. **NEAR MISSES WERE +40 POINTS WITH NO NAME.** The riskiest thing in the game paid less than
    one gate and told you nothing.

### What I changed
- **FORMATIONS (`genRings`).** Every 4-9 gates the generator switches shape: DIVE (long straight
  fast line), SLALOM, fast WEAVE, opening CONE, tight CLUSTER (gates at 44 % spacing — a reaction
  test), HOOK (one hard cut) or the old WALK. Offsets are absolute around a drifting spine, the
  amplitude is derived from the lateral reach a player actually has in the time available, and a
  final clamp caps every gate-to-gate jump at `reach*1.3+4` — **a formation can never make a gate
  unclearable**. Verified: the bot still threads drop 1 at the old rate.
- **A SKILL LADDER.** PERFECT is now the inner 44 %->26 % (shrinks with the drop) and a new
  **BULLSEYE** is the inner 20 %->11 %: 3x points, +250, a white shock and 12 sparks. Same button,
  three answers, and the deep skill finally means something on drop 16.
- **BONUS OBJECTIVES.** `OBJ_KINDS` / `makeObjs` / `updObjs`: 2-3 per drop (3 on the hard ones and
  the timed modes), drawn from what the drop actually has (coins, perfect, combo, gate %, hazards
  slipped past, dash pads, shutters, overdrives, no-damage, bullseyes). They tick live in a dark
  pill strip under the drop chip, pay 1500-2500 the instant they land (burst + shock + chime +
  float), and are listed with ticks on the result card. Streamed modes exclude the gate-count one
  (their `rings` is 0). Driven every frame, not on score change.
- **THE COMBO MILESTONE IS A FLOAT, NOT A HEADLINE.** It now pops beside the combo chip at the
  bottom-left. Banners are reserved for OVERDRIVE / AIR DASH / SLAMMED / the end of a drop.
- **THE RANGES ARE MOUNTAINS.** The profile has real high-frequency peaks (`|sin(a*17.3)|^3`) and
  the crest ramp reaches 92 % of the biome ridge hue instead of 25 %. First frame in 14 rounds
  where the horizon reads as a mountain range.
- **THE GROUND DISSOLVES SOONER.** `fog.far` 3300 -> 2650 max, `near` 1150 -> 980. The blocks and
  the moire are gone; the ranges are `fog:false` so the horizon itself is untouched.
- **DROPS ARE ~22 % LONGER** (height x2.5, gates x2.1): drop 1 is 34 gates / ~55-80 s.
- **BURN is no longer an orange slab.** Same smoked glass as the other readouts with an amber rule
  and a soft glow — round 12 removed exactly this and round 13 put it back.
- **Score numbers are grouped** (`fmt`) in the HUD, the level cards and the result card. Level
  cards now show gate count + a 5-pip difficulty bar instead of a meaningless gold figure.
- **The kid has emissive** (suit + skin, ~0.26-0.30) so he never goes muddy on the pad.
- **Near misses are named and paid**: crow +150 ("CLOSE!"), storm +200 ("THUNDERHEAD"), spark,
  shock, 20 ms hit-stop, and a live objective counter.

### Still weak (start the next round here)
- **THE NEXT GATE IS OFTEN HALF OFF THE BOTTOM OF THE FRAME.** You thread one and the next is 27 m
  below, i.e. at y~690 of 720. The camera rig is documented as untouchable, but this is the single
  most repeated complaint left and it needs a real fix (raise the look-down, or pull the ring line
  up by tilting the column).
- **THE OBJECTIVE NUMBERS ARE STILL GUESSES.** Coin/prefect/combo thresholds are formulas, not
  measured. The bot completes ~1 of 3; a human would do better but I have no measurement.
- **THE FAIL SIDE IS UNTESTED.** Every verification run this round won. CHAIN cost the bot three
  hearts in 12 s on drop 18 — the timed modes may simply be too hard now that columns are longer.
- **CHAIN AND SKY RUN HAVE NEVER BEEN SEEN END TO END** with objectives in place.
- **THE CLOSE PROPS ARE STILL ROUND-12 WEAK** (barns read as confetti, conifers are single cones).
- **THE GATE RINGS ARE STILL FLAT MATTE PLASTIC** — no inner glow, no depth cue beyond opacity.
- **THE MENU CARD IS STILL THE ROUND-8 CREAM RECTANGLE.**
- **NO AUDIO VERIFICATION AT ALL** (14 rounds; headless Chrome cannot hear it).
- **NO TOUCH TESTING**, no narrow-viewport pass.
- **THE FORMATION NAME IS NEVER SHOWN.** The player feels the shape change but is never told, so
  an unexpected CLUSTER can read as unfair. A 1-word banner on the first gate of each formation
  would fix that cheaply.

Old rounds, still true: `shock()` is camera-facing and must NOT be used for anything on the ground
(use `dustRing`); the camera rig must stay a shallow-ish look-down or the gates leave the frame;
the menu backdrop is a low orbit looking up the column; the OFF-LINE warning must stay driven by
the aim point and must not fire before the 1.6 s grace; bloom is wired up but deliberately OFF
(white smear); keep `window.__dbg()` (the follow bot needs `nscr`, `pad`, `chute`, `ended`).
