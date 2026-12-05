# golf — NOTES

## Iteration 31 (R27 — art direction: value, materials, ground, effects)

Brief: visual quality only — lighting, materials, colour, composition, effects, HUD; nothing may
look placeholder. Played it properly (15 frames: menu, tee-off, a real mouse drag putt, the roll and
shard pick-up, holes 1/9/13/21, the sink, the result banner, the scorecard, the level grid, Rush).

### The 10 worst problems at the start of this round
1. **The regolith was a mottled lavender sheet.** Two overlay layers painted big DARK ovals (maria
   0.34, the "big ring" layer 0.40), so the plain carried a field of soft dark stains reading as
   mould / water damage in every single frame.
2. **Giant pale DOUGHNUTS lay on the plain.** The mid-ground "impact rim" was a raised lathe annulus
   with nothing inside it and a bright albedo — at every play distance it drew a 20-40 m inflatable
   ring. The most asset-pack-looking shape in the game.
3. **Turf and regolith were the same value.** #68c99d under a 3.7 sun + 1.18 hemi + 1.17 exposure
   clips to near-white, so the fairway had no silhouette and two thirds of every frame was one flat
   pale field.
4. **The bunkers were fried eggs.** A cream disc fading to nothing at the rim, a fat torus doughnut
   for a lip, 0.22-alpha ripples: bright blob, dark ring, no boundary, no depth.
5. **Every particle was a hard-edged BOX.** The moon dust was 240 tiny additive white squares
   scattered over the fairway — paper litter, not dust, and no atmosphere at all.
6. **The celebration was a wide shot of nothing.** 8.7 m at the hole's own steep pitch made the cup
   30 px in a frame two thirds regolith, and the confetti drifted across the SKY instead of out of
   the hole. The result word was also misspelled **"EAGIE"**.
7. **The hole-intro toast duplicated the HUD card** word for word ("HOLE 13 · AIRLOCK / PAR 4" 200 px
   from a card that says exactly that) for the first 1.5 s of every hole.
8. **Every lamp pylon read as a small grey TRAFFIC CONE** on the fairway — a dark metal cone shade
   against a bright plain.
9. **The horizon was one paper cut-out.** Two ridge bands at nearly the same value, no aerial
   perspective: a flat purple sticker with a hard seam into the plain.
10. **The mid-ground boulders were BRIGHTER than the ground** (0x807e99/0x9b99b0 on a pale plain), so
    they read as pale paper folds lying ON the regolith. And the menu footer was 10.5 px at #7f8fb5
    — unreadable, looked like a rendering fault.

### What changed
- **THE PLAIN IS A DUSTY SHEET (1, 2).** Both dark-oval layers gone: the big-ring layer is back to
  interior-only shading at 0.075, the maria are six huge 0.13 patches at 0.20, and the 300 hard
  0.50-alpha pits in the base map are 190 smaller 0.30 ones. Relief now comes from GEOMETRY — the
  rim is a tight low bowl (peak at 0.54 r) with a dark graded FLOOR disc at 1.24 r filling it.
- **THE VALUE LADDER IS FIXED (3, 10).** Turf #68c99d → **#4fb98d** with 0.20 mow bands (they
  mipmapped away at 0.11); regolith albedo 0xdad8e6 → **0xc3bfd6**; boulders → **0x5f5b78 /
  0x7b7794**, env 0.42. Fairway → stone → regolith → sky are now four distinct steps.
- **BUNKERS ARE BOWLS (4).** A lathe berm (turf level outside, dropping to the sand) replaces the
  torus; the sand is a HARD-edged circle on a gradual lunar grey-cream ramp; ripples at half
  strength; pebbles moved onto the outer apron.
- **DUST IS DUST (5).** `particleSystem()` grew a `soft` mode — a camera-facing quad with a gaussian
  alpha at 0.42 opacity. Puffs are 0.55 m billboards that swell and fade, sand has its own warm
  palette. The drive-off puff is halved so it stops blowing out into the ball's glow.
- **THE SINK IS A HERO SHOT (6).** 8.7 m/steep → **6.6 m at pitch 0.33**; a tight confetti FOUNTAIN
  out of the cup (chips 0.19 → 0.115 m); sink rings 5 m → 3.4 m at 0.42; light pillar 0.5/6 m →
  0.30/4.2 m so they stop eating the cup. "EAGIE" → "EAGLE" in both places.
- **THE TOAST IS NOW A GOAL (7):** "SINK IN 7 · BANK 3 SHARDS / PAR 4 · 2 FOR THREE STARS".
- **THE PYLONS ARE LAMPS (8):** cream ceramic reflector with the lamp's own colour glowing inside.
- **THE SKYLINE HAS DEPTH (9):** three bands on an aerial-perspective ramp — pale/cool at 222 m, mid
  at 206 m, deep/warm at 178 m — each hazier at its base.
- **"MEDAL ★★★" before the first putt is now "TARGET PAR ★★★" (10).** The menu footer is 12 px at
  #b9c8e8 on its own frosted chip.

### Still weak (honest — the next round starts here)
1. **25-40 % of every frame is still empty regolith** (holes 13/16/21, top-right on 1/9). The plain
   is clean now, which makes the emptiness MORE visible. It needs a foreground anchor (a lit mast or
   a rock cluster inside the near wedge) or a tighter fit — not more texture.
2. **The floating greens are appliances.** The upper platform on hole 9 is a box with a pale lid: a
   fridge. The hull plating does not read at that distance.
3. **The Earth is a pale washed ball** — more moon than "big pastel Earth" — and on the menu it is
   the biggest art asset on screen. It wants deeper oceans, whiter clouds and a limb.
4. **The regolith is clean but flat** at 40-120 m; the pebble field does not read there and the
   annulus is again nearly empty. It needs a VALUE step (darker near, hazier far).
5. **The turf stripes may now be too strong** on short platforms (hole 1 shows 5 bands over 12 m).
6. **The pylon heads bloom into white blobs**; the bloom threshold (1.12) is low enough to eat them.
7. **No new mechanic, hole or content** — still the 21 holes that landed by R23.
8. **Nobody has played a full 21-hole round end to end**; every sink test still uses `__M.sink()`.
9. **No daily seed, no modifiers, no fail state beyond the stroke cap.**
10. **The scorecard and level-select panels are still plain tables** — readable, but the least
    art-directed surfaces left in the game.

## Iteration 30 (R26 — bugs, controls, camera and game feel)
R26 fixed the near-black "paper scrap" rocks (a second rockMat that no earlier pass had touched),
anchored the Earth out from under the menu scrim, made SELECT HOLE 7x3 so 21 holes fit above the
fold, made every modal close every other one, added speed streaks driven by real ball speed, gave
the bunkers a berm, and shrank the "your turn" pop ring. Its own honest list — hole 21 needs a
rebuild, the roll dust is invisible at the play camera, the mid-ground is too pale, framing leaves
25-40 % empty, turf is flat — is what R27 attacked (1, 3, 5 and the dust are now done; framing and
hole 21 are not).

## Iteration 29 (R25 — full playthrough polish)
17 frames. The world was still NIGHT after R24: real daylight pass on regolith, boulders, hull
plating, hemi fill, fog and exposure. Also the scorecard showed 16 of 21 holes (now two columns),
the camera went claustrophobic near the pin, the HOT STREAK pill sat on the HUD card (HUD height is
now measured), "MEDAL 3 stars" appeared before the first putt, the black ring on the ball, pale
bubble trail beads, grey locked gear.

## Iteration 28 (R24 — light, HUD, camera, juice, scorecard)
Exposure/fill lift, a full 21-row scorecard, a pin-following camera ceiling, stretched trail beads
and roll dust, BEST/MEDAL chips, menu chips 11 to 7.

## Iteration 27 (R23 — new content)
MAG RAILS, CRACKER BOULDERS, holes 19-21 (SHATTER POINT, MAG RAIL, SMASH AND RUN), the 7th ball
QUASAR CORE, map glyphs and legend entries. Course is 21 holes / par 84.

## History (earlier rounds, summarised)
- **R22** — art direction: mid-ground band, purple haze gone, pylons are lamps, messages docked left.
- **R21** — ball livery, turn ring, cup beacon, menu footer. **R20** — regolith void, sink
  celebration, one modal at a time. **R19** — live hole map, hazard briefing, visible gust lanes.
- **R18** — crumble bridges, holes 16-18. **R17** — Earth relit, regolith rebuilt, boulders to the
  skyline, power gauge. **R16** — bugs, camera, first ten seconds.
- **R15** — analytic framing, lane yaw, level select with difficulty. **R14** — moon points, hot
  streak, ranks, reactive sound. **R12** — lighting/art pass: exposure, bloom, mountain rings,
  craters, frosted HUD. **R11** — camera around the ball, world relit.
- **R10** — ghost comet, aim contrast, end-card loop, scorecard. **R09** — camera, hazard
  legibility, rush depth, rift geometry. **R08** — SHARD RUSH mode, jet vent, rogue pod drifter,
  rifts, holes 10-12. **R07** — grade pass, faceted crystals, light masts.
- **R06** — controls and the first ten seconds. **R05** — compact HUD, contact disc, shards as a
  mulligan, gear perks. **R04** — collectible goal, unlocks, ball skins, horizon rocks, sink beam.
- **R01-R03** — first build: nine holes, level select, moon theme, windmill/loop/mover, audio,
  particles, bloom, hit-stop, IBL, confetti.
