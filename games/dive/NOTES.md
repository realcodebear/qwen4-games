# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (BULLSEYE = 3x, PERFECT = 2x, 5 perfect in a row = free OVERDRIVE), BURN for 2x,
ride AIR DASH pads, grab coins, dodge crows / storms / whirlwinds / drones / lasers / slam gates /
**drift mines**, thread **pulse gates** on the wide beat, bank **link pairs**, pop the chute and
stick the bullseye on the beacon pad.
**20 drops + SKY RUN + CHAIN. 7 biomes (green/autumn/storm/dry/dusk/ice/NIGHT).** Every drop also
carries 2-3 live BONUS OBJECTIVES. 1-3 stars + S/A/B/C rank + medal, 4 suits, endless top-3 board,
`#all` unlocks all (`#slam` also forces shutter gates).

## Round 18 — focus: NEW CONTENT (three new objects, four new drops, one new biome)

### The 10 worst problems I saw this round (menu, select, 4 drops played with the follow bot)
1. **NO NEW VERB IN FIVE ROUNDS.** Round 13 added shutters and air dash; since then every drop has
   been "the same hoop, more of them, faster". The difficulty curve was numeric, not mechanical.
2. **THE LAST DROP WAS THE 16th.** Ember Sky closed the game at level 16 and the two modes were the
   only content after it — the card grid literally ran out of story.
3. **EVERY HAZARD IS PARKED OR ORBITS A POINT.** Crows circle, storms drift 4 m, drones hover.
   Nothing in the game ever CROSSSES the corridor, so there was no traffic to weave through.
4. **A GATE IS ALWAYS THE SAME SIZE.** 18 rounds of a fixed hole. There was no timed target at all.
5. **TWO GATES WERE NEVER ONE OBJECT.** Every gate scored alone; there was no reason to plan a
   route through two gates as a pair.
6. **THE FIELDS WERE LITTERED WITH COTTON WOOL.** 46 near wisps + 24 far puffs = white popcorn all
   over the farmland in every single frame; the speed cue it bought was worth less than the mess.
7. **THE NIGHT/ICE BIOMES WERE A LIE.** "Frost Reach" is green fields under grey sky; nothing in the
   game happens after dark, so the palette has no arc across 20 drops.
8. **22 CARDS DID NOT FIT.** Adding drops to a 6x3 grid pushed the title off the top and the tip off
   the bottom of a 720 px screen (checked — it did, hard).
9. **THE LINK/PULSE OBJECTIVES DID NOT EXIST**, so new content would have had no goals attached.
10. **NO TEST HOOK.** `__dbg()` exists but there is no way to jump to a drop, so rounds 13-17 never
    saw levels 10-18 at all. (That is why four rounds of "new content" shipped unreviewed.)

### What I added
- **DRIFT MINES** (`makeMine`, `P.mines`). A spiked, banded orb with a red hazard ring that SLIDES
  out and back along a straight line across the corridor (16-30 m sweep, 5-11 m/s), bouncing inside
  an 88 m box. One touch = a heart + a shard explosion + shake + hit-stop; slipping past inside
  9.5 m = `CLOSE! +250` and counts toward the CLOSE objective. They sit ON the leg you are flying
  70% of the time, so they are traffic, not scenery.
- **PULSE GATES** (`P.pulse`). The hoop BREATHES between 60% and 100% of its radius on a per-gate
  rhythm. `r.R` is the LIVE radius, so the collision test, the perfect/bullseye zone, the aim
  assist and the OFF-LINE warning all follow the breath for free. Violet hoop, a bright white mouth
  ring that scales with the beat and goes pure white on the wide part, and a static inner IRIS
  showing the narrowest it will ever get. Spread on the same even rhythm as the shutters and never
  two in a row.
- **LINK GATES** (`P.links`). Two consecutive gates joined by a glowing VIOLET TETHER (a two-layer
  additive tube that updates every frame). Thread one and the cable goes amber; thread the partner
  inside 3.4 s and the pair is BANKED: `LINK!` float, +1200-5200, a jet refill, a mint shockwave and
  a banner. The tether turns mint when banked. This is the first thing in the game that makes you
  plan two gates as one move.
- **FOUR NEW DROPS**: 17 Pulse Alley (ice), 18 Twin Sky (dusk), 19 Minefall (storm), 20 Nightfall
  (NEW night biome, FINAL DROP — everything at once: pulse + links + mines + shutters + dash).
- **NIGHT BIOME**. Deep indigo sky, cold dark ground, dim blue key light; the emissive gates, coins
  and mines are the brightest objects in the frame instead of the dimmest. 7 biomes now.
- **NEW OBJECTIVES**: `BANK n LINK PAIRS`, `THREAD n PULSE GATES` (auto-added to the drops that have
  the content, filtered out of the pool elsewhere).
- **`window.__go(i)`** — jump straight to a drop. Use it; four rounds of content went unreviewed.
- Level select compacted and scaled so 22 cards fit a 720 px screen with the title and the tip.
- Cloud litter cut: near wisps 46 -> 20 (further off the line), far puffs 14+10 -> 9+7.

### Still weak (start the next round here)
- **THE TETHER IS TOO BRIGHT AND THICK.** Up close it reads as a jet plume / laser, not a cable.
  Halve the radius, drop the white core to 0.12, and fade it out within 40 m of the camera.
- **I NEVER SAW A MINE ON SCREEN.** They are generated (Minefall shows 15) but in three test runs
  none was in frame — the sweep may be too slow / too wide. Verify with `__dbg` and consider
  placing them ON the next-gate leg and making the sweep perpendicular to the fall line.
- **THE PULSE GATE IS STILL SUBTLE AT DISTANCE.** The mouth ring only reads inside 60 m. At 300 m it
  is a plain violet hoop. It needs a pulsing halo sprite scaled with the beat.
- **THE DUSK BIOME IS STILL MUDDY** (olive/brown ground, mauve haze). Round 17 fixed green only.
- **ICE IS STILL GREEN FIELDS.** `ground` is a MULTIPLY, so no tint can whiten a green field texture.
  Needs a second additive snow sheet or a re-tinted field texture per biome.
- **NIGHT IS PRETTY BUT DARK**: the top of the frame goes maroon under the warm `#grade` vignette.
  Needs a per-biome grade tint. The 71-gate final drop has never been played to the pad.
- **NO TOUCH / NARROW-VIEWPORT PASS, EVER. NO AUDIO VERIFICATION AT ALL (18 rounds).**
- **SKY RUN and CHAIN have never been seen end to end with any of this code** (the new objects do
  stream — mines/tethers are cleaned up — but nobody has watched it).
- **THE LINK BONUS WINDOW IS A GUESS** (3.4 s) and the objective thresholds still are.
- 60 fps is UNPROVEN with 200x200 terrain + 1060 trees + mines + tethers. `F` toggles the readout.
- THE MENU KEY ART IS STILL ABSTRACT and does not show any of the new content.

### Rounds 1-17, still true
- `shock()` is camera-facing and must NOT be used for anything on the ground (use `dustRing`).
- Keep `window.__dbg()` — the follow bot needs `nscr`, `pad`, `chute`, `ended`.
- There are two `.float` CSS rules historically; the SECOND one wins (round 17 replaced the second).
- The OFF-LINE warning must stay driven by the aim point and must not fire before the 1.6 s grace.
- The level cards need `#lvcards .lv` nth-child rules, not hard-coded pixels.
- Round 16 pacing is the baseline: fall x1.42, gate every 1.25 s, lateral 34 m/s. Round 17's terrain,
  altitude fog, smoked-glass HUD and float style are all still in place and still wanted.
- The `for(const L of LEVELS)` scaling loop at the end of the LEVELS block runs on EVERY level:
  new fields must be added there too (mines is; pulse/links are counts of gates, left alone).
