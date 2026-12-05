# Neon Drift - iteration notes

## Round 23 - focus: NEW CONTENT (2 hazards, 1 mechanic, 2 sectors) + the off-road void

### Older rounds, condensed
* **R5-R9** - hero car rebuild, engine trails, sector palettes, combo, shield /
  overdrive / magnet pickups, near-miss chains, the lane threat strip, touch.
* **R10-R14** - car proportions, wet asphalt, the sweeper, tractor beam,
  interceptor, nitro pads, checkpoints, reactive music, tamer bloom.
* **R15-R17** - hazard chevron bug, wreck camera, the sun, ridge + city bands,
  hover pods, HUD plates.
* **R18** - seeker mines, plasma sentries + lances, three sectors, the
  featured-threat system, threat-strip range bars.
* **R19-R20** - the heat economy, live objective chips, boost VFX as screen
  spokes, hazards de-bloomed, objective ticking, hazard density every 62 m.
* **R21** - camera snap on launch, hull value, monotonic speed curve, lens
  commits to a lane change, threat strip grew, `window.DBG` exists.
* **R22** - the black point came back (grade pass), particles became sparks
  instead of bokeh, the car got grounded light and dark paint, the menu became
  glass, the threat strip became a map of the road.

### NEW CONTENT THIS ROUND

1. **THE SPIKE RAKE** (`spike`). Twenty-two rounds and every hazard was a thing
   you steer *around* - Space only ever cleared a void or the odd gate, so half
   the control panel was decorative. The rake is a wide serrated bar between two
   end posts across 2-3 lanes that **RISES out of the tarmac** as you close on it
   (fully up by 30 m). At diff > 0.55 it can span **all five lanes** - the first
   hazard in the game you cannot dodge, only jump. Flying it pays +60.
   Acid yellow so it never reads as the orange sun or the orange gate.
2. **THE PHASE CORE** (`pcore`) + the **PHASE** mechanic. A new pickup: 6.5 s
   where `hit()` is diverted - the impact shatters instead of damaging you, you
   keep the combo, and each save burns 1.6 s of the window so it is a burst of
   aggression, not a get-out card. The hull wears a wireframe cage, a new HUD
   chip counts the window down, and hitting a rake while phased SHATTERS it for
   240 x heat.
3. **TWO NEW SECTORS**: **18. The Grinder** (4200 m, forge-orange world, spike
   featured) and **19. Phase Run** (5200 m, ultraviolet world, spike + phase
   cores feeding a wall of pods). Both added to Endless / Time Attack mixes,
   both get their own palette, both appear on the sector grid with stars.
4. **THE OFF-ROAD LEVEES** - see below; the single biggest frame change since
   R22 and it makes every new hazard read against a real edge.

### The 10 worst problems I could see at the start of the round

1. **THE OFF-ROAD WAS A VOID** (open since R17, worst one). The lattice sits
   11 m below the road with its alpha multiplied to nothing, so the outer third
   of every frame was flat black and the highway had no edges.
2. **THE JUMP BUTTON WAS DECORATIVE.** Nothing in 17 sectors required it on
   purpose, so the control scheme was two lanes and a jump for holes.
3. **THERE WAS NO RISK/REWARD ITEM.** Shield and overdrive are both pure
   comfort; nothing in the game ever turned a hazard into a scoring chance.
4. **THE ROAD HAD NO EDGES AT ALL** - you could not tell where the carriageway
   ended except by the two pink lines painted on the tarmac.
5. **THE NEW SECTORS WOULD HAVE INHERITED THE WRONG PALETTE** - PALS is indexed
   by sector number and the two new entries were inserted before Time Attack,
   which turned Phase Run's world toxic GREEN (found in a screenshot).
6. **LONG POP TEXT RAN OFF THE SCREEN.** "JUMP IT - OR FIND THE GAP" was 26
   characters in a zero-width shrink-to-fit box anchored 12 % from the right.
7. **THE SPIKE RAKE WAS INVISIBLE** on first build: the pool reset scaled the
   whole InstancedMesh to 0.12 and the rise window only opened at 46 m, so it
   was an 8 px sliver.
8. **THE PHASE WINDOW HAD NO FEEDBACK** - no chip, no hull change, no timer.
9. **THE MENU STILL HIDES THE HERO IMAGE** (open since R22): the sector panel
   is a big violet slab over the sun and the car.
10. **CITY WINDOWS ARE STILL CONFETTI** and the speed spokes still cross the sky.

### What changed

**LEVEES (1, 4).** A new 200x4 ribbon mesh runs the whole length of the road,
one wall each side, 3.1 m tall: a dark panel, seams every 9 m, a light band that
scrolls at road speed, a fast thin runner, a base glow where it meets the
tarmac, and a hot coping line on top. It follows `roadX/roadY/roadBank` exactly
like the road does, it is fogged and palette-tinted (`uA` = magenta side,
`uB` = cyan side, from the sector palette). The highway now reads as a channel
cut through the city and the frame has edges. Tuned down twice - the first
version bloomed the right half of the screen into a cyan wash.

**SPIKE RAKE (2, 7).** InstancedMesh teeth over a dark housing, two end posts
with lit caps so the structure reads at 120 m and the open air above it is the
promise that you can fly it. Rises over 96 -> 44 m. Collision is
`bottom < 0.92 && up > 0.35`, so a real jump clears it. New threat card, teach
banner, threat-strip painting, near-miss rewards, shatter VFX when phased.

**PHASE CORE (3, 8).** New pickup mesh (violet octahedron, two rings, wire
shell), new chip with a draining bar, a wireframe cage around the hull, violet
trail motes, and a `hit()` diversion with its own burst, ring, hit-stop, shake
and score pop.

**SECTORS + PALETTES (5).** Two sectors, two palettes, FEAT entries, mix
entries for Endless and Time Attack. Palette order fixed so Time Attack keeps
its lime world and the two new ones get theirs.

**POPS (6).** `width:max-content` + `max-width:min(420px,78vw)` and the anchor
moved to 23 % from the right, so threat text wraps inside the frame.

### Verified
Zero console errors on the menu, launch, lane change, boost, jump, both new
sectors, a forced spike collision ("SKEWERED BY A SPIKE RAKE" on the death
panel), a forced phase window, and a full autopilot run of sector 1 to 892/900 m.

### Still weak - start here next round

* **THE SPIKE RAKE IS STILL SMALL ON SCREEN.** The teeth read at 30-60 m but at
  120 m it is a yellow line. It needs a ground warning decal that pulses ahead
  of it, or the posts need to be taller.
* **PHASE HAS NEVER BEEN PLAYED FOR REAL.** The core only spawns from
  `pPhaseRun` and from a rake pattern at diff > 0; no end-to-end run has picked
  one up and shattered a hazard with it. Test it with `window.__neon.G.phase = 6`.
* **THE MENU STILL HIDES THE HERO IMAGE** (9) - untouched, and it is now worse
  because there are 19 sector cells.
* **CITY WINDOWS STILL CONFETTI**, **SPEED SPOKES STILL CROSS THE SKY** (10).
* **THE LEVEES ARE UNTESTED AT HIGH CURVATURE** - they are offset laterally only,
  so on the tightest bend the outside wall may sit closer than the inside.
* **THE GRINDER WORLD IS MONOTONOUS ORANGE** - sun, walls, rake and haze are all
  the same hue; it needs one cool accent.
* Checkpoints still have no stakes; Zero Hour, Time Attack and Endless have
  still never been played end to end; touch controls untested since R21.
