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
  near-black stubble. HUD compacted, level names no longer clipped.
- R22 art direction pass: chaff rebuilt as tumbling hair-thin slivers, sunset split into
  warm light / cool shadow, the barn got a real pitched roof, the HUD was re-skinned as
  warm barn wood, mountains got baked gradients + snow caps, hero lighting on the combine
  rear, three crop colour drifts, pasture patches, tamed sheaves, deeper sky, menus
  re-skinned, night headlights toned down.
- R23 content: SUPPLY CRATES (turbo / magnet / spare grain, instanced, gem + glow column),
  BLITZ score-attack mode, HEXAGON field shape, five new fields (22-26), crow wings fixed,
  contracts extended to crates + blitz, menu grid reflowed.

## Round 24 (this round) - focus: fun and depth
Played 22 PNGs: menu at 26 and 29 fields, level 1 driven + win panel, level 3, level 22
crates, blitz HUD, night/sunset fields, and the new storm field from the chase cam, the
overview and mid-strike (the cloud, the rain shaft, the bolt, the lodged patch).

### The 10 worst problems found
1. **21 of the 26 fields had exactly one kind of pressure** - a clock. Everything else
   (crows, weeds, locusts, rival) is static or local, so the run never changed shape.
2. **The field had no weather, ever.** The single most obvious missing thing in a game
   about harvesting before the rain, and the one hazard that could not move.
3. **Nothing in the game could punish a good line.** Once the chain was up you could
   drive the same optimum row for the whole run and never lose anything.
4. **Lodged/damaged crop did not exist as a state** - the crop could only be "standing"
   or "cut", so the plot had exactly two looks for 26 fields.
5. **The minimap only ever redrew when a cell was cut**, so nothing that moves (and the
   storm especially) could ever be shown on it.
6. **Rain read as snow.** The first build was a Points cloud: 1500 white dots that hung
   in the sky and looked like flakes, not rain, from both the chase cam and the overview.
7. **Rain streaks were 7 m long** on the first LineSegments build - the cell looked like
   a bundle of white noodles standing in the field.
8. **The storm cell was invisible from inside.** From the chase camera the cloud is above
   you and the shot is level, so "am I in the rain?" had no answer except a HUD line.
9. **A yield penalty would have made the goal unwinnable.** Storm fields needed a target
   discount or the run could become mathematically impossible - a fail state the player
   cannot see coming.
10. **The menu tagline and grid were pinned at 26/28 fields**, and the level card had no
    way to describe a weather field.

### What changed
- **NEW SYSTEM: THE STORM.** A rain cell with a real centre, radius and velocity crosses
  the valley during the run. Telegraphed with a HUD countdown ("STORM - INBOUND 25s"),
  drawn on the minimap as a blue disc with a direction arrow, and it lodges the crop it
  passes over.
  *LODGED CROP is a new crop state*: the card is tipped 1.15 rad, scaled to a third of
  its height, widened and recoloured to a wet dark khaki, with the canopy floor quad
  darkened under it. A lodged patch is a legible dark swath from every camera.
  *Cost*: damp grain weighs 45%, so a lodged cell fills the tank at 45% and scores at
  75%, with a "-42% DAMP" popup, a toast, an alarm and wet grey-green chaff. Capped at
  20% of the plot so the storm always costs you time, never wins.
  *Handling*: inside the cell grip drops 30%, the wind shoves the heading off your line
  and the canopy rolls in sheets.
- **STORM VFX**: a two-layer dark cloud disc overhead (118 + 88 units, opacity tied to
  strength), 1500 slanted rain streaks as ONE LineSegments (recycled at the ground,
  slant scales with the wind), a jagged additive lightning bolt whose vertex strip is
  rewritten on every strike, a cold full-screen flash, screen shake scaled by distance
  and a Web Audio THUNDER - a filtered noise crack plus a 58->28 Hz sub rumble, delayed
  and muffled when the strike is far away - over a rain bed that swells with wetness.
  A new `#rainVig` overlay takes the whole frame cold and dim while the cell is on you.
- **Travelling gust** added to the crop wind shader (`uGust`): a wide sine sweeps the
  plot so the canopy rolls in bands under the storm instead of jittering uniformly.
- **NEW CONTRACT** "Lodge less than 9% / 12% of the plot" - live, and it dies the moment
  the cell has flattened too much, with a fail tone and a toast.
- **THREE NEW FIELDS, 27-29**: Rain Chase (day, hex of rain, crates), Squall Line
  (sunset, circle, weeds + storm), Tempest (night, hex, rival + weeds + locusts + crates
  + the storm of the season). 29 fields, 87 stars. Target discounted 13% on storm fields.
- **Minimap redraws at HUD rate while the storm is live**; the storm row in the HUD panel
  switches between the inbound countdown and "STORM OVERHEAD - n% lodged".

### Verified
Zero console errors on every run: fresh load, `#all`, level 1 driven and won, levels 28
and 29 booted and driven, the storm field fast-forwarded to mid-crossing in follow,
overview and cinematic, 50-60 fps throughout, non-storm fields unchanged (no storm HUD
row, no gust, cloud hidden).

### Still weak (start the next round here)
- **The storm is still only three fields.** The obvious next step is a storm *wave* -
  a second cell, or a cell that comes back - and a "dry rows first" scoring bonus so
  beating the rain is worth more than raw speed.
- **Crows still read as black slabs** when they fly low over the crop (open since R18):
  flat black, no underside, and they cast a shadow that lands as a black smudge.
- **The crop is still one painted blade texture** (open since R21); drill rows are
  invisible at the chase angle. Per-cell UV offset or a second blade texture is the fix.
- **Auto drive ignores crates, blitz and the storm** - a demo run never shows the R23/R24
  layers, and it will happily drive into the middle of the cell.
- **The bolt is a straight-ish white pole**, not a branching fork; and there is no light
  from the strike on the ground (a one-frame point light or a bright ground decal).
- **Balance is still unplaytested by a human.** The 45% damp yield, the 20% lodge cap and
  the 13% target discount are all guesses. Sound has never been heard (headless).
- **No windrow/baling payoff**: the straw you leave behind is decoration. A baler pickup
  that turns finished passes into cash would close the loop.
