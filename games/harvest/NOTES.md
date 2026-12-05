# Harvest Day - round notes

## Earlier rounds (condensed)
- R1 rules/feel: start screen, fences, collisions, mud, wheat rebuild, grain economy,
  barn guidance, minimap, day timer + ranks, driving feel, audio, camera.
- R2/R4 art + campaign: ACES + bloom, skies, mountains/clouds/pond/windmill, glass HUD;
  level shapes, stars, skins, localStorage, golden sheaves, chain multiplier, popups.
- R5-R7 world: slim stalks, bigger plots, neighbour farms + hedgerows, camera rebuilt,
  tilled soil texture, steering authority, GL-point dust pool.
- R8-R11 content: crows, night stage + headlights + fireflies, 16 levels, windrow mounds,
  real sheaf models, cut milestones, drill rows, medal chips.
- R12-R13 grade: crop regraded, real time-of-day tinting, sky rewritten, overview became
  an angled drone shot, cumulus clouds, contact shadows, HUD tightened.
- R14-R15 juice + grade: cut VFX rebuilt, off-field boundary fixed, unload tower + camera,
  HUD restructured, end-game pressure, dust/chaff darkened, grain ears stopped shadowing.
- R16 bugs/feel: crop regraded twice, drill rows structural, three-quarter chase rig,
  delivery rebuilt as a moment, ragged plot fringe, intro-cutting bug fixed.
- R17 art direction: canopy floor quad per cell, lighting rebalanced + warm rim light,
  sky gradient rewritten, pasture rebuilt, follow rig in polar space, bloom threshold up.
- R18 content: TUMBLEWEEDS (pooled instanced hazard), THE RIVAL FARM (clone combine,
  race bar, minimap ring, OVERTAKE banner), levels 17-21.
- R19 fun/depth: BONUS CONTRACTS - two deterministic side goals per field, live HUD
  block, banner + chime + payout on the win panel, best count per field on the card.
- R20 layout + rig: start screen rebuilt to fit 720p, chase rig lowered 4x closer,
  hero light + per-panel emissive on the combine, crop AO ramp lifted, 60 fps restored.
- R21 THE CROP REBUILD: crossed vertical cards with a painted 34-blade canvas texture.
  Fixed the black half, the distant speckle, the plywood fringe, the windrow, the
  near-black stubble.  HUD compacted, level names no longer clipped.
- R22 art direction pass: chaff rebuilt as tumbling hair-thin slivers, sunset split into
  warm light / cool shadow, the barn got a real pitched roof, the HUD was re-skinned as
  warm barn wood, mountains got baked gradients + snow caps, hero lighting on the combine
  rear, three crop colour drifts, pasture patches, tamed sheaves, deeper sky, menus
  re-skinned, night headlights toned down.

## Round 23 (this round) - focus: NEW CONTENT
Played 22 PNGs: menu (21 and 26 fields), level 22 driven, every crate kind collected,
turbo driving, blitz HUD, blitz win panel, blitz level card, night level 24, sunset
finale 26, level 1 win panel, all five new levels booted and driven.

### The 10 worst problems found
1. **No new content since R18.**  21 fields, the same four hazards (crows, locusts,
   weeds, rival) and one goal shape (deliver tonnes).  Nothing to discover.
2. **Flying crows were aeroplanes.**  `abs(flap) * 3.2 * CROW_S` scaled the wing mesh -
   whose natural length is 1.15 - up to x13, so a scared crow crossed the sky as a
   15-metre black glider.  It was in every screenshot of every round and nobody saw it.
3. **The HUD still advertised a grain hopper on a mode that has none** (found while
   building the blitz: "GRAIN TANK 1.9 / 60.0 t" over a field you never unload at).
4. **The win panel showed "0 LOADS / 0.0 t GRAIN"** on the score-attack mode.
5. **Crates (first pass) were invisible**: a 1.5 m box sitting at soil level inside a
   1.9 m canopy, dark brown, no colour code.  It read as a dirt lump.
6. **The level grid was hard-coded to 7 columns for 21 fields** - adding fields would
   have pushed the card past 720p.
7. **The tagline word list stopped at TWENTY-TWO**, so 26 fields would print "26".
8. **The contract list had nothing to do with the new content**, so a new mechanic could
   never appear as a side goal.
9. **The star rules were delivery-only**, so any non-delivery mode could only ever win
   two stars.
10. **The menu card still said "finish with Ns to spare"** for a mode where the clock
    is the whole game.

### What changed
- **NEW MECHANIC: SUPPLY CRATES.**  Wooden part crates scattered through the plot at
  header height (so the canopy cannot swallow them), each with a coloured gem, a glow
  column and a ground ring.  Three kinds, cycled by placement:
  *TURBO* (cyan) - 1.6x acceleration and a 1.5x top speed for 9 s, blue-white exhaust
  flare, extra cut shake; *MAGNET* (violet) - every remaining sheaf is dragged to the
  machine for 14 s with a violet trail; *SPARE GRAIN* (gold) - 30% of the hopper
  capacity plus 700 x chain points, with a grain burst.  Pickup: 30 straw shards in the
  crate colour, dust, popup, banner, toast, chime, shake, hit-stop.  Pool-free: 4
  InstancedMeshes, one per part, counts rewritten each frame.
- **NEW MODE: BLITZ.**  A short clock, no barn, pure score attack.  The HUD swaps the
  hopper row out for a "BLITZ - SCORE ATTACK" goal bar that tracks the score against
  two medal thresholds derived from the size of the plot, the clock is relabelled
  BLITZ CLOCK, the medal chips name the two scores and the cut %, the win panel reports
  the score / crates / top chain instead of loads and tonnes, and the record line is
  the blitz best score.  Stars: survive = 1, score = 2, cut % = 3.
- **NEW FIELD SHAPE: HEXAGON** (three edge tests against the three normals; flat top
  and bottom, points left and right).  Used by two new fields; the minimap and the
  dirt bed follow it for free.
- **FIVE NEW FIELDS, 22-26:** Supply Drop (hex + 8 crates, introduces the mechanic),
  Blitz Furrow (80 s blitz), Night Drop (night, weeds, 7 crates), Blitz Cross
  (95 s blitz on the cross), Harvest Finale (hex, rival + weeds + locusts + 9 crates).
  26 fields, 78 stars.
- **Crow wings fixed** - flight flap now folds between 0.5 and 1.3 of the natural span.
- **Contracts extended to the new content**: "Collect N supply crates", "Use 3 turbo
  kits", "Score N in the blitz"; the old first-load contract is suppressed on blitz
  fields.  The blitz contract is scored off the live number in the HUD.
- **Menu**: the grid reflows to 4 rows of 7 without touching the card height, the
  tagline reads TWENTY-SIX, the level card explains BLITZ fields (score + cut, no barn
  runs) and lists crate counts, and the star line names the score medal.

### Verified
Zero console errors on every run: fresh load, `#all`, all five new levels booted and
driven, all three crate kinds collected (crate count 8 -> 7, tank +246 cells, TURBO
bar in the HUD), blitz HUD, blitz win panel, level 1 normal win panel, night and sunset
fields.  60 fps in follow on every new field.

### Still weak (start the next round here)
- **The crop is still the weakest surface** (open since R21): one painted blade texture
  repeated on every cell, drill rows invisible at the chase angle.  Two extra blade
  textures chosen per cell, or a per-cell UV offset, is the fix.
- **Auto drive ignores crates and blitz**, so a demo run never shows the R23 layer and
  the blitz auto-run just sits at the start of a row until the clock dies.
- **Crates float.**  They are readable but they hover above the canopy on purpose; a
  small straw pedestal or a sunk-in shadow would sell them better.
- **The windrow still reads as dark slabs** in cinematic; the plot edge still has no
  warning cue; trees and hedgerows are still cheap low-poly blobs.
- **Balance is unplaytested by a human.**  The blitz thresholds (20 pts/cell for two
  stars, 1.45x for three) are a guess from one scripted run - a real player may find
  24,800 trivial or impossible.  Turbo at 1.5x top speed may be too strong on a big
  field.  Sound has never been heard (headless).
- **No weather yet.**  A moving storm cell (rain, flattened crop, reduced grip) is the
  obvious next hazard and the one thing the field still lacks.
