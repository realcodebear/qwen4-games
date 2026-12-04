# Harvest Day - round notes

## Round 1 (this round) - focus: bugs, controls, camera, game feel
Rewrote most systems. Original file kept in `scratch/harvest_old.html`.

### The 10 worst problems found (by playing with shot.mjs)
1. **No start screen at all** - the brief asks for one; the game just began.
2. **Fence had no rails.** The instanced-rail builder compared points that were
   never adjacent, so `rails` was empty: the fence was a row of floating posts.
3. **Hay bales were standing inside the wheat field** (and trees near it), so the
   combine got physically stuck - auto drive dead-stopped after 84 cells.
4. **Auto drive was broken**: it picked a start point across the field, drove
   out through the fence (no collisions existed at all) and harvested nothing.
5. **Wheat looked like scattered popcorn / a tiled floor.** Root cause found by
   hiding `headMesh` at runtime: the head instances were never scaled with the
   plant height, so every stalk poked out of the canopy as a dark cube.
6. **Cut ground read as a dirt road**, not as harvested stubble (stubble was
   0.34 high, olive, head hidden).
7. **Tank filled in ~15 s**, so the player was shunted to the barn every 15 s,
   with no arrow, marker or distance telling them where the barn was.
8. **Zero collisions**: you drove through the fence, barn, silo, trees, bales
   and pond; the only limit was a hard clamp at +/-122.
9. **No win/lose state** - only a "field done" panel that is unreachable in
   practice (4096 cells at ~25 cells/s plus barn runs).
10. **Camera hid the whole show.** From the chase cam the red header and the
    cutting action are completely behind the cab; nothing told the player
    wheat was being cut except a thin strip of colour.

### What changed
- **Start screen** with title, one-line how-to-play, key legend, "Start harvest"
  and "Watch auto drive". HUD fades out while the menu is up; an attract camera
  slowly orbits the combine and frames it beside the card. Any movement key or
  Enter starts the game. Camera snaps straight behind the machine on start.
- **Fence rebuilt**: rails are now generated per side (correct adjacency), two
  26-wide gates (north + south) with gate posts, and the fence is real
  collision geometry.
- **Collisions** for fence, barn, silo, hay bales and trees (two circles on the
  machine: body + header, circle-vs-circle and circle-vs-box with push-out).
  Impact = speed loss, camera shake, dust puff, thud sound. The pond is now a
  mud trap: heavy drag, brown spray, a hint telling you to reverse out.
- **Bales/trees moved out of the field**; the field is now completely clear.
- **Wheat rebuilt**: heads are a merged 3-box geometry (chunky silhouette),
  scaled with plant height so the canopy is continuous, patch-based colour
  variation, travelling wind wave instead of per-plant noise, darker soil.
- **Cut wheat** now collapses to a pale straw stubble carpet - clearly lower and
  lighter than standing wheat - plus bright chaff and dark chaff thrown out of
  the header and a chaff plume behind the machine.
- **Grain economy**: tank 1800 cells (36 t) shown in tonnes, ~3 loads per field
  instead of ~10. Unloading works with any amount over 6% (no more "tank not
  full" wall), grain arcs into the barn doorway, delivered tonnage is counted.
- **Barn guidance**: pulsing golden unload ring, additive light beam over the
  barn, and a screen-space arrow with live distance that appears past 80% tank.
- **Minimap** (bottom left, canvas): live cut pattern, gates, barn, heading
  arrow. This is what makes the field readable.
- **Day timer + ranking**: 7:00 of daylight, countdown turns red under 45 s.
  "Daylight ran out" panel with rank (S..D), field %, time, loads, tonnes,
  plus "Play again" and "Keep harvesting" (overtime). 100% still gives the
  original "FIELD DONE!" panel.
- **Driving feel**: brake on Space, speed-scrub in corners, mud drag, speed
  FOV kick, body roll/pitch/bob, front wheel steer angle, dust off the field,
  engine sound with two detuned oscillators + wind bed, chop/pour/thud/chime/
  fanfare. Sound is ON by default and starts on the first gesture.
- **Cameras**: Follow re-tuned to a steeper 3/4 chase (20.5 high, 19 back, looks
  11.5 ahead) - tested 5 configurations; this is the lowest camera at which the
  red header and the swath in front of the machine are actually visible. Wheel
  zooms. Overview raised so clouds no longer block it (clouds hidden in
  overview, moved up to y 96-132). Cinematic kept.
- Keys added: Space brake, 1/2/3 cameras, T day/sunset, P auto drive, R reset.

### Still weak (start the next round here)
- **The header is still hidden by the cab from the follow camera.** Geometrically
  it cannot be seen from directly behind at any sane camera height; only the red
  ends stick out. Cinematic/side views show it beautifully. Needs a real fix:
  an offset/shoulder cam, a cam that swings to the side while cutting, or a
  cut-away cab.
- **Auto drive only averages ~12 cells/s** (manual is ~25). Rows are 6.2 apart
  with a 7.8 header so it re-cuts overlaps, and it slows to 5.5 for the U-turns.
  A proper serpentine with rounded ends and lookahead would roughly double it.
  It can still get stuck on the row-end transitions; the un-stick logic is a
  blunt instrument (reverse + skip a row).
- 100% harvest inside 7:00 is hard for a human; most games will end at 40-70%.
  Either lengthen the day, widen the header, or score on tonnes instead of %.
- No post-processing (only a CSS vignette). No shadows softening tweaks, no
  bloom on the beacon/sunset.
- The land outside the fence is a flat green plane with sparse tufts - bland.
- Sound is unverifiable headless; the mix (engine vs chop vs wind) is a guess.
- The pond mud has no visual for the water surface itself being disturbed.
- Headless runs sit at 60 fps normally but dipped to ~48 fps while auto drive
  was laying chaff continuously; worth trimming particle counts if a real
  machine is slower.
- `shot.mjs` changed mid-round and no longer supports `eval:` / `shot:` actions,
  so debugging now needs a temporary `window.__` hook in the game (I added and
  removed one this round).
