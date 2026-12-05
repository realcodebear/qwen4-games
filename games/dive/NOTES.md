# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (PERFECT = dead centre = 2x, 5 in a row = free OVERDRIVE), BURN the jet pack for 2x
points, grab coins to refill the jet, ride updrafts, grab AIR DASH pads to go supersonic, dodge
crows / storms / whirlwinds / drones / lasers / SLAM GATES, pop the chute (SHIFT flares), stick
the bullseye on the beacon pad.
16 drops + SKY RUN + CHAIN. 6 BIOMES. 1-3 stars + S/A/B/C rank + GOLD/SILVER/BRONZE medal,
4 suits, endless top-3 leaderboard, `#all` unlocks all (`#slam` also forces shutter gates).

## Round 13 — focus was NEW CONTENT. Two new mechanics, six new worlds, three new drops —
## plus two rendering bugs found only by looking at frames.

### The 10 worst things in the frames I reviewed
1. **THE HORIZON WAS A CUT, NOT A HORIZON.** `camera.far` was 4200 while `fog.far` reached 4800:
   the ground was clipped at 4200 m and the whole band between the far clip and the true horizon
   rendered as bare sky. Every tall drop had a hard straight line across the middle of the frame.
2. **THE SKY DOME PAINTED OVER THE WORLD.** The dome is r=2600 and the ground runs to 4500, so on
   any tall drop the dome surface was NEARER than the far ground and, being depth-tested, it drew
   over all of it — every hill and 2 km of field replaced by haze.
3. **THE HORIZON RIDGES WERE A BOWL RIM.** At 1700-3600 m radius they sat 20-37 deg BELOW the
   horizon from 1500 m up, so instead of hills they were a smooth ellipse circling the player.
4. **EVERY LEVEL LOOKED IDENTICAL.** 13 drops, one green farmland, one white sky, one palette.
   The drops got numerically harder but the world never changed — no sense of journey at all.
5. **THE RIDGE TINT WAS A DOUBLE MULTIPLY.** First attempt tinted the ridge material by the target
   colour, but the vertex colours already bake a ramp against the green-horizon hue: three ranges
   turned into navy paper bands across the frame.
6. **DECORATIVE HOOPS IN THE SKY.** The gust end-caps (20 m pale-cyan tori) and the whirlwind's
   23 m flat warning ring hung in open sky. In a game where a hoop means "fly through me" those
   are lies — review frames kept showing a clean white ellipse over the horizon with nothing in it.
7. **EVERY GATE WAS THE SAME OBJECT DOING THE SAME THING.** 13 rounds of "fly through the middle
   of a hoop". There was no aiming decision, no timing on the core object.
8. **THE ONLY SPEED VERB WAS "GO SLOWER OR SPEND JET".** Nothing in the game ever made you faster
   on purpose. The fall rate was a tax, never a choice.
9. **THE MISS BUDGET SHRANK WHILE THE COLUMNS GREW** (11 down to 6 on 50 gates = 88 % accuracy
   with the weakest aim assist). The bot lost drop 14 in seconds.
10. **"MISSES 11" READ AS "YOU MISSED 11 TIMES"** in the first second of every drop.

### What I changed
- **THE HORIZON IS REAL.** `camera.far` 4200 -> 13000 (near 1), the ground and the macro layer
  9000 -> 24000 m (texture repeat rescaled so the parcels keep their 1800 m tile), fog far capped
  at 3300. The ground now dissolves into haze long before any geometry ends.
- **THE SKY DOME IS A SKYBOX**: `depthTest=false`, `renderOrder=-1000`. It can no longer occlude
  anything, ever.
- **RANGES MOVED OUT** to r=5000/7600/11000 and made ~2.4x taller, so they hug the horizon at any
  altitude instead of ringing the player. Their vertex ramp is now RE-BAKE per biome
  (`ridgeRing` stores `userData.ts`) instead of being baked once against the green horizon.
- **SIX BIOMES** (`BIOMES` + `applyBiome`, called from `buildLevel`): Summer Vale, Amber Vale,
  Storm Front, High Desert, Golden Hour, Frost Reach. Each re-tints the sky shader, fog, key and
  fill light, the ground (a MULTIPLY over the field texture, so the parcels keep their shape), the
  macro layer, the cloud shader and all three ranges. The biome name is printed in the level chip.
- **NEW MECHANIC — SLAM GATES.** Every Nth gate grows an iron shutter over its MIDDLE on a 3.6 s
  cycle (open 2.4 s, 0.35 s telegraph with a strobing red rim, shut 0.85 s). The lid only covers
  the inner 62 %: the outer band is ALWAYS open, so a player who reads it is never hit by luck.
  Flying into a shut lid = CLANG, combo dead, you are bounced sideways — but NO heart and NO miss
  budget, because it is a timing test you can see coming.
- **NEW MECHANIC — AIR DASH PADS.** Hex plate + down-arrow + falling curtain of cyan sparks
  (deliberately NOT a torus). 3.2 s of 1.4x fall speed, DOUBLE points, +9 fov and a cyan cone
  trail — for 28 % less steering authority. The first thing in the game that makes speed a choice.
  Own cyan combo readout, own sound, own banner.
- **THREE NEW DROPS**: 14 Iron Rain (shutters, High Desert), 15 Dash Lane (dash pads, Frost
  Reach), 16 Ember Sky (everything, Golden Hour, the new FINAL DROP). SKY RUN and CHAIN also got
  shutters, dash pads and biomes.
- **MISS BUDGET** now scales with the column (`rings*.22+4-idx*.28`, 7..14) instead of shrinking.
- **HUD**: "MISSES LEFT". **Level select** is a 6x3 grid (18 drops fit a 720 px screen); the card
  padding came down with it.

### Still weak (start the next round here)
- **THE AIR DASH PAD HAS NEVER BEEN SEEN IN A SCREENSHOT.** The shutter gate is verified (frames
  of `#all,slam` show the iron lid + hazard bars + red rim inside the hoop), but no frame of drop
  15 has caught a dash pad. Check `window.__dbg().dashes` and get eyes on it.
- **THE SLAM GATE HAS NEVER BEEN PLAYED.** It renders, but nothing has flown into a shut lid, so
  the CLANG bounce, the 14 m/s sideways kick and the "no heart / no miss" fairness rule are all
  untested in play. Tune it against a real run before trusting it.
- **THERE ARE STILL FAINT HORIZONTAL STREAKS NEAR THE HORIZON** (~6 pale lines, localised, on the
  24000 m ground). Almost certainly texture minification at extreme distance; anisotropy is 16 but
  the far band may need a mip clamp or the far ground simply needs more haze.
- **THE RANGES NOW READ AS A PALE FLAT BAND** rather than mountains — I pulled them out to fix the
  bowl but over-corrected; the crests need to be darker/bluer per biome.
- **THE CLOSE-UP PROPS ARE STILL ROUND-12 WEAK**: barns are 8x5.4x11 boxes that read as red
  confetti, conifers are single cones, the pad's clearing is a pale halo.
- **THE GATE RINGS ARE STILL FLAT MATTE PLASTIC** — no inner glow, no depth cue beyond opacity.
- **THE MENU CARD IS STILL THE ROUND-8 CREAM RECTANGLE**, now also holding 18 level chips.
- **NO AUDIO VERIFICATION AT ALL** (13 rounds; headless Chrome cannot hear it). The two new
  voices (sClang, sDash) are untested.
- **NO TOUCH TESTING**, no narrow-viewport pass. **EMBER SKY AND THE NEW MODES UNTESTED END-TO-END.**
- **THE DIFFICULTY NUMBERS ARE STILL GUESSES.** The follow bot threads ~40 % of drop 14; it is a
  bad player, but I have no human measurement to say whether that is fair.

Old rounds, still true: `shock()` is camera-facing and must NOT be used for anything on the ground
(use `dustRing`); the camera rig must stay a shallow-ish look-down or the gates leave the frame;
the menu backdrop is a low orbit looking up the column; the OFF-LINE warning must stay driven by
the aim point and must not fire before the 1.6 s grace; bloom is wired up but deliberately OFF
(white smear); keep `window.__dbg()` (the follow bot needs `nscr`, `pad`, `chute`, `ended`).
