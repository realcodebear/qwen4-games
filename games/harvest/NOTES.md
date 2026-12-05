# Harvest Day - round notes

R1 start screen, fences, collisions, mud, wheat rebuild, grain economy, barn
guidance, minimap, day timer + ranks, driving feel, audio, camera re-tune.
R2 full art pass (ACES + bloom, brighter wheat, stubble, chase cam, skies,
mountains/clouds/trees/pond/windmill, glassmorphism HUD). R3/R4 campaign with
shapes, stars, skins, localStorage, golden sheaves, chain multiplier, popups,
per-level goals and clocks. R5 slim stalks, bigger plots, sky/fog matched,
neighbour farms + hedgerows. R6 camera rebuilt, tuft v2, own stubble mesh,
steering authority. R7 material pass, riding shadow box, tuft v3, GL-point dust
pool, tilled soil texture, HUD tightened. R8 crows, night stage + headlights +
fireflies, 14 levels total, level-start beat. R9 windrow mounds, real sheaf
models, goal ghost segment, cut milestones, brighter night, wider chase cam.

## Round 10 (this round) - focus: full playthrough polish
Playtested with 19 screenshots: menu, first seconds, driving, turning,
overview, cinematic, auto drive (60 s / 130 s / 150 s runs), the LEVEL COMPLETE
panel, "Next field", sunset and night.

### The 10 worst problems at the start of the round
1. **The windrow was a field of giant flat yellow pancakes.** Every cut cell
   drew a big icosahedron plate at a random yaw, so two minutes of harvesting
   looked like the field had been covered in dinner plates. This was the single
   worst thing on screen.
2. **The wheat read as pale popcorn.** Vertex-colour tips went above 1.0, so the
   grain heads blew out to white through ACES; the whole crop was a mass of
   bright blobs with no tonal depth.
3. **The combine was still a featureless green box.** The "grain tank" mesh was
   hidden *inside* the body, so the one piece of machine that tells you how the
   run is going could never be seen.
4. **The auto driver stalled after its first barn trip.** Three runs (60 s,
   130 s, 150 s) all ended at exactly 21 % cut: it went to the barn, came back
   and then sat in a corner for the rest of the day. The whole campaign is
   unwinnable on auto and the pacing looked broken.
5. **The plot had no edge.** The dirt bed was only ~1 unit wider than the crop,
   so the wheat stopped dead on the grass and it was impossible to tell from the
   chase camera where the field ended.
6. **The grass outside the fence was littered with pale paper trash.** 2400
   lone 0.6 x 1 boxes at lightness up to 0.62 plus pure-white flowers read as
   scattered rubbish over every green field.
7. **The goal meter still said 0 % for a whole load** while 10 t sat in the
   tank; the ghost segment was there but the number did not move.
8. **The level clock was far too tight.** Auto drive needed ~185 s for a 161 s
   clock on level 1 - a loss with the crop half standing.
9. **Score popups landed on top of the HUD panel** ("HALF AWAY" was half hidden
   behind the info card at the left edge).
10. **The grass texture repeated every ~87 units**, so the ground near the
    camera was one flat green with no detail at all.

### What changed
- **Windrow rebuilt as a real swath.** New `windGeo` is a low flat base + narrow
  crown + ten loose side strands (12 boxes) lying along local +X; instances are
  **snapped to the grid** (not the jittered plant position) and rotated to the
  travel heading recorded per cell in a new `wdir` array, with a 2.34 length so
  adjacent cells overlap. Consecutive passes now tile into continuous, orderly
  golden rows and a cut field looks harvested instead of damaged.
- **Crop regraded.** Stalk/head vertex gradients pulled below 1.0, instance
  lightness jitter cut roughly in half, hue/saturation tightened, head instance
  scale 1.28 -> 1.16. The field is deeper gold with visible structure instead of
  white popcorn; it still reads well at sunset and under headlights.
- **Open grain tank.** The body now carries a raised four-walled tank with a
  yellow rim; the grain block rises inside it, so the chase camera shows the
  tank filling and emptying. Exhaust stack and auger moved clear of it.
- **Auto drive stall watchdog.** If no cell has been cut for 5 s while the tank
  has room, `autoResume()` re-aims at the row with the most standing wheat.
  Level 1 auto drive went from 21 % to 36 % cut in the first 60 s and now
  finishes the level with 2 stars.
- **Headland.** The dirt bed is now 7 units wider than the crop bounding box on
  every level, so each plot has a readable tilled edge.
- **Grass cleaned up.** Blades are placed in tussocks of 4-6, shorter and much
  darker; white flowers removed from the palette and halved in size; grass
  texture repeat 30 -> 120.
- **Goal meter tells the truth**: the row reads `10.4 / 16.2 t +0.7t tank` and
  the percent reads `64% › 100%` (delivered › delivered + in tank).
- **Pacing**: MAXF 18 -> 22, acceleration 13.5 -> 16.5, auto straight speed
  16 -> 19, clock formula /17 -> /15 with slightly larger load allowance.
- **Popups** are clamped away from the HUD panel and the field map.

### Still weak (start the next round here)
- **The core loop is still straight-line driving.** The watchdog fixed the stall
  but there is still only one hazard (crows); no rival traffic, no weather, no
  timed side objectives between loads.
- **Auto drive is a watcher, not a rival.** It now completes level 1 but slowly,
  and it never chases a score, so "watch" mode has nothing to compare against.
- **The sunset palette is very red** - the crop goes orange-brown and the sky
  and ground fight each other.
- **No medal chase inside a level**: stars are decided at the end only, so there
  is no mid-run "I am on pace for 3 stars" tension.
- **The cab still does not silhouette.** The tank helped, but from directly
  behind the machine is still a green slab with a grey grille.
- **Boulders are flat grey litter** and the triangle headland still has no hedge.
- **Sound mix is still unverifiable headless.**
- **The windrow ridge does not turn properly at the headland** - U-turns leave
  short stubs where the direction changes between cells.
