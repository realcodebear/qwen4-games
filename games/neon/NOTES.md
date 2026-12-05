# Neon Drift - iteration notes

## Round 13 - NEW CONTENT: the sweeper, the tractor beam, and an interceptor that never leaves

Focus: real new content (two new sectors, two new hazards/pickups, one new
enemy AI, guard rails). Everything old still runs.

### Older rounds, condensed
* **R5-R9** - nine rounds on the hero car (finally an angular 12-point wedge).
  Rebuilt the engine trails as ribbons, the 3-point light rig, sector
  palettes, badges, combo, shield/overdrive pickups, phase walls, ramps,
  head-on traffic, drones. R9 added the lane threat strip, touch controls,
  three named challenges per stage, near-miss chains and an FPS guard.
* **R10** - rebuilt the car as an angular wedge, deleted ~20 box parts, added
  a rear wing and canards, fixed the boost grade wash and the FOV kick.
* **R12** - art direction: killed the hot-pink env-map horizon that was
  painting the car flat magenta, raised the chase camera to 3.20 m, gave the
  car real height and a two-tone deck, rebuilt the tail as one full-width
  light bar, added a top light, wet-asphalt terms on the road, and turned the
  four corner brackets into a canopy frame.

### The 10 worst problems found at the start of R13

1. **THE ROAD HAD NO EDGES.** The carriageway ended in a bright magenta line
   and then nothing but grid, so you were driving on a painted stripe in a
   void. (Open since R9.)
2. **ZERO NEW CONTENT SINCE R9.** Same 13 patterns, same 11 hazards, no new
   decisions. The whole game was one idea repeated for 13 rounds.
3. **NO ENEMY THAT PERSISTS.** Every hazard is a parked object you pass once.
   Nothing chases you, nothing races you, nothing has a state machine.
4. **THE THREAT STRIP WAS ANONYMOUS.** Five unlabelled coloured rectangles
   floating under the goal bar read as a debug artifact, not a HUD.
5. **THE DECK PLATE WAS THE BRIGHTEST SURFACE ON THE CAR.** At 0xa9b4f5 the
   top of the car was one flat lavender slab and the silhouette was lost.
6. **THE WING WAS WIDER THAN THE TAIL AND HOTTER THAN THE TAIL.** A bright
   cyan bar sitting on top of the tail lamp, hiding it.
7. **ORBS WERE ONLY WORTH GRABBING IF YOU HAPPENED TO BE IN THE LANE.** There
   was no way to build a run across five lanes on purpose.
8. **NO SECTOR HAD ITS OWN WORLD FOR THE NEW CONTENT** - any new hazard would
   have inherited one of the twelve existing palettes.
9. **THE CAR NEVER LOOKED LIKE IT WAS RACING ANYBODY.** Pure time trial.
10. **JUMPING WAS ALWAYS THE ANSWER** to gates and voids; nothing in the game
    told you "you cannot jump this".

### What changed

**GUARD RAILS (1).** `RAILS = 44 x 9 m` instanced slabs at +-ROAD_HALF+0.42,
dark body with one hot top edge (magenta left / cyan right). They follow the
road curve, follow the banking and are recycled with the camera, so the
carriageway is finally a channel. 88 instances, one draw call each.

**SWEEPER - a hazard you cannot jump (2, 10).** `makeSweeper()`: a 5.5 m dark
slab, a scrolling hazard field on both faces, hot top/bottom bars, gold caps,
a rail on the tarmac showing it moves, a ground decal and a holo above. It
slides from lane 1 to lane 3 and bounces, at 0.34-0.64 lane/s. Collision is
`h < 2.3`, so **Space does nothing** - it is a lane decision, and the threat
strip paints the two lanes it currently covers (not where it started).

**TRACTOR BEAM - a new way to play the combo (7).** `makeMagnet()`: a violet
horseshoe with pink/cyan poles. On pickup: 8 s where every orb inside 62 m is
dragged towards your lane and back towards you, the grab radius goes 1.8 ->
3.4 m, and it throws violet motes. Always spawned in front of a long orb
ribbon so the payoff is legible. New `#magChip` HUD chip.

**THE INTERCEPTOR (3, 9).** A rival hover car built as a sharp red wedge -
narrow loft, deck spine, outboard intake fins, a rear wing on struts, a red
light bar, twin exhausts, a red wash thrown down the road ahead of it.
It is a full state machine (`approach / block / pull / hold`):
* `gap` = metres ahead (+) or behind (-). It always closes at 1.6-6.6 m/s;
  **boosting shakes it off** (-17), its own draft helps (-7), 'pull' breaks
  away (+16).
* In `block` it commits to your lane, shows a pulsing reticle and honks.
* Level with your door -> it takes you out (a shield or overdrive eats one).
* Tuck inside 5-34 m behind it -> **SLIPSTREAM**: +0.42 boost/s and a 260 pt
  DRAFT every 2.5 s.
* Past 120 m it is **SHAKEN**: +500 and it resets closer, so it never leaves.
* New HUD: a **pursuit rail** at the bottom (player pinned at centre, the red
  marker slides, a centre-out danger bloom, "85 M AHEAD" readout) plus a red
  edge vignette that scales with closeness and a two-tone siren. When it is
  behind you and blocking, the game yells MOVE.

**TWO NEW SECTORS (8).** `Redline Club` (3800 m, blood-orange palette, sweep
+ tractor) and `Interceptor` (4600 m, gunmetal/siren-red palette, `rival:
true`). Endless turns into a duel after 2500 m. Both added to the Endless and
Time Attack mixes. Two new palettes; Time Attack keeps its old lime world.

**CAR + HUD (4, 5, 6).** Deck plate 0xa9b4f5 -> 0x5d68ad so the trim is the
brightest thing again. Wing 1.58 -> 1.30 wide, leading edge 0.9 -> 0.42,
endplates from 0.54-deep blocks to thin fins. Threat strip now carries a
"LANE THREAT" label and lane numbers 1-5.

### Verified
Zero console errors on: menu, launch, lane changes, jump, boost, tractor
pickup, orb pull-in, sweeper spawn and kill, sector 12, sector 13 with the
interceptor at 85/14/-9 m, interceptor kill, and the win panel.

### Still weak - start here next round

* **THE CAR STILL READS AS A BOAT.** It is better but the tail is still a
  flat slab and the nose is never seen. It needs a tapered tail and the
  camera needs a three-quarter beat on launch so the silhouette registers.
* **THE INTERCEPTOR IS UNFAIR FROM BEHIND.** You cannot see it at all, so the
  only warning is the rail, the vignette and a yell. It wants a rear-mirror
  inset or the camera pulling back when it is on your bumper.
* **THE INTERCEPTOR ONLY APPEARS IN ONE SECTOR** and in Endless after 2500 m.
  It should be an escalating thing: two interceptors, or one that gets faster.
* **THE SLIPSTREAM IS INVISIBLE.** No tube of light, no speed change on the
  rival, no camera push. It reads as a HUD number, not a place.
* **THE SWEEPER IS TOO EASY TO MISS AT NIGHT.** Its pink field is close to the
  sweeper's own colour, so at 100 m it is a blob. It wants a white core.
* **THE TRACTOR BEAM HAS NO SCREEN PRESENCE.** No field, no ring, no colour
  shift - just orbs sliding sideways.
* **The lane lines are still the brightest thing on the road** and they fight
  every hazard for attention.
* **The off-road grid is still brighter than the road on the left**, and the
  dark triangle in front of the sun still reads as a glitch (open since R12).
* **The floating lamp heads are still floating** - the mast is too thin to see
  (open since R9).
* **No new music.** Three new mechanics and the soundtrack never changes.
