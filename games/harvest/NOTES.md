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
- R12-R13 grade: crop regraded twice, real time-of-day tinting, sky rewritten, overview
  became an angled drone shot, cumulus clouds, contact shadows, HUD tightened.
- R14-R15 juice + grade: cut VFX rebuilt, off-field boundary fixed, unload tower + camera,
  HUD restructured, end-game pressure, dust/chaff darkened, grain ears stopped shadowing.
- R16 bugs/feel: crop regraded twice, drill rows structural, three-quarter chase rig,
  delivery rebuilt as a moment, ragged plot fringe, intro-cutting bug fixed.
- R17 art direction: canopy floor quad per cell, lighting rebalanced + warm rim light,
  sky gradient rewritten, pasture rebuilt, follow rig in polar space, bloom threshold up.
- R18 content: TUMBLEWEEDS, THE RIVAL FARM (clone combine, race bar, OVERTAKE banner),
  levels 17-21.  R19 fun/depth: BONUS CONTRACTS (two side goals per field, live HUD block).
- R20 layout + rig: start screen rebuilt for 720p, chase rig lowered, hero light +
  per-panel emissive, crop AO ramp lifted, 60 fps restored.
- R21 THE CROP REBUILD: crossed vertical cards with a painted 34-blade canvas texture.
- R22 art direction pass: chaff slivers, sunset split warm/cool, barn pitched roof,
  HUD re-skinned as barn wood, menus re-skinned.
- R23 content: SUPPLY CRATES, BLITZ score-attack, HEXAGON field, fields 22-26.
- R24 THE STORM: moving rain cell that LODGES the crop, telegraphed on HUD + minimap,
  grip loss + wind shove, slanted rain, bolt + thunder.
- R25 perf + polish: windrow rebuild (1.16 M -> 150 k tris/frame), pale stubble,
  adaptive resolution, `window.__dbg()`.
- R26 bugs/feel: frozen first 2 s removed, chase rig rebuilt around the header, overview
  became a tactical drone, beacon rebuilt, night made playable, REAL pause (Esc).
- R27 art direction: sky rewritten (real blue at the play angle), horizon RIDGE GEOMETRY
  replaces the paper cones, crop regraded #5 (floor no longer the picture), sunset crop
  un-browned, clouds given volume, HUD type up.

## Round 28 (this round) - focus: NEW CONTENT (hogs, the grain truck, 5 new fields)
Played 13 PNGs: menu, the first seconds of level 1, follow / cinematic, level 30 menu
card, level 30 driven to the ring road and loaded at the truck, level 31 in the follow
and the drone view, level 33 with a full sounder, and the horn mid-blast.

### The 10 worst problems (seen in the screenshots or found while playing)
1. **Nothing new since R24.** 29 fields, six mechanics, and every field from 22 to 29 was
   a reshuffle of crates + weeds + storm. The brief for this round was content and the
   valley had run dry.
2. **One way to bank grain.** Every level was the same barn shuttle: cut, drive to the
   north gate, pour, drive back. No decision, no risk, no read on the map.
3. **No ground enemy.** Crows fly, locusts fly, tumbleweeds roll, the rival drives. There
   was nothing alive on the plot that reacted to the player.
4. **The chase camera was on top of the machine.** 14.4 units back / 12 up put the
   combine across a third of a 720p frame and hid the crop it was about to cut - the
   single most-watched thing in the game (open since R26).
5. **The minimap was frozen.** `mapDraw()` only ran while a storm was live, so crows,
   the rival, the sheaves and every pickup sat as ghosts on it for the whole run.
6. **Arrow keys broke the menu.** Down in the level grid selected a field and then
   instantly launched field 1, so the grid could only ever be played with a mouse.
7. **HUD rows overflow the panel.** Long label + long value ran straight off the right
   edge of the 200 px barn-wood card.
8. **The level tagline could not count.** The words array stopped at THIRTY, so field 34
   printed the number "34" in the middle of "THIRTY-FOUR FIELDS".
9. **Hogs read as brown loaves.** At first pass they were a single flat brown instanced
   box-shape at 1.4 scale, lost in 2.4 m of wheat, invisible from the cab.
10. **Golden sheaves still read as pale clay blobs** (open since R22, visible bottom
    right of every gameplay frame) and the pasture beyond the fence is still flat felt.

### What changed
- **WILD HOGS - a new enemy and a new control.** A sounder of up to 16 feral hogs
  wallows through the plot and ROOTS UP the crop (a rooted cell is destroyed, not
  harvested, capped at 3.5% of the plot so it stings but can never make a level
  impossible). They back off from a combine at 15 m, and every 8-18 s one of them
  panics and CHARGES at 18 u/s - dodge it or eat `HOGGED! -5 s`, a combo break,
  hit-stop and a screen flash. The answer is the **air horn (H)**: a two-tone
  sawtooth blast, an expanding light ring over the whole plot, dust kicked off
  every hog, and score for every animal inside 45 m. Six-second cooldown, shown
  live in the HUD. Two-tone geometry (bristle body, pink snout and ears baked into
  the vertex colours), 2.05 scale, and every hog carries a slow trail of turned-soil
  dust so it can be found in the crop and in the drone view.
- **THE GRAIN TRUCK - a new way to bank grain.** A rig runs a fixed circuit on the
  dirt ring road outside the fence and STOPS at four points for 14-16 s (blinking
  beacon, tailgate drops, amber pad ring + light column - the same visual language
  as the barn pad). Hold E alongside it and the auger swings out over the trailer,
  the heap grows, and the load is banked at **1.35x the barn rate plus +6 s of
  daylight**. Miss the window and it drives on. It starts parked at the stop in
  front of the barn gate so the player meets it on frame one. New HUD row
  (distance + countdown + progress bar), amber square on the minimap that blinks
  while it is waiting, dust off the exhaust, and a toast the first time it stops.
- **Five new fields (30-34)** on the existing difficulty curve: **Road Crew** (the
  truck), **Sounder** (7 hogs), **Market Day** (hogs + truck in the cross),
  **Hog Wild** (11 hogs + tumbleweeds + the rival), **The Long Haul** (the finale:
  hogs, rival, locusts, crates, storm and the night truck).
- **Three new contracts**: horn N hogs, take a road load, lose fewer than the hog
  allowance to the sounder (ticks live and dies when the plot is ruined).
- **BUG FIXES**: the minimap now redraws every HUD tick instead of only during a
  storm; the arrow keys no longer launch field 1 out of the level grid; the count
  words run to FORTY; HUD rows are short strings and cannot overflow the panel.
- **CAMERA**: the chase rig is pulled back and up (18.6 back / 14.6 up, look-at
  thrown to 9.5) so the swath, the pests and the headland are all in frame.
- **Test aid**: `#all` still unlocks everything; `#lv30` opens the menu on field 30
  and `#lv30go` jumps straight in.

### Verified
Zero console errors on every run: fresh load with no `#all`, `#all`, level 1 driven
and cut in follow and cinematic, level 30 driven to the ring road and LOADED at the
truck (4.8 t banked, tank emptied, score paid), level 31 in the follow rig and the
drone view with the horn firing, level 33 with the full sounder, and the 34-field
level-select grid. 60 fps in every shot.

### Still weak (start the next round here)
- **The hogs are still boxy** and share one instanced mesh, so they all face and
  gallop in lockstep-ish; a leg animation or a second instanced mesh for the heads
  would sell them. They also never leave the plot, which is a little unfair.
- **The truck's model is plain** - a cream box trailer. It needs a tarp, mud guards
  and a cab interior, and the load stream should arc from the auger, not the pipe.
- **Auto drive ignores the truck, the hogs and the storm** (open since R24) - the
  demo mode is now the weakest part of the game because it cannot use the new loop.
- **Golden sheaves still read as pale clay blobs** and the neighbour pasture is
  still flat felt green with a razor-sharp seam to the headland.
- **The canopy is still noisy up close** (hard alpha edge, no mipmaps) and the cut
  swath still barely reads from the cab against pale stubble.
- **Draw calls 600-800**; merging the static world (fence, bales, trees, hedges) is
  still the big perf win nobody has taken.
- **Balance is still unplaytested by a human**, and sound has never been heard
  (headless). The +6 s road credit and the 3.5% hog allowance are guesses.
