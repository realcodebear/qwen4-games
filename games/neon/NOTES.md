# Neon Drift - iteration notes

## Round 7 - art direction: the car, the trail, the world

Focus was purely visual: lighting, materials, colour, composition and HUD.
No gameplay or level changes this round.

### The 10 worst problems found (from 12 screenshots)

1. **The engine trails were a necklace of beads.** R6 replaced the tearable
   strip with an `InstancedMesh` of soft additive quads, one per history point.
   They overlapped into a lumpy dotted line down the middle of the tarmac -
   the single ugliest thing on screen, and it was the brief's hero effect.
2. **The exhausts were two solid white arrowheads** stuck to the tail. They
   were open-ended cones seen from behind at 0.34 additive opacity (0.76 while
   boosting), so bloom turned them into opaque paper triangles.
3. **The nearest towers were four blurry 60-pixel rectangles.** A 4x4 window
   tile on a 64 px canvas, and the closest tower stood 62 m out, so the whole
   facade magnified into flat cyan/pink blocks floating in the skyline.
4. **The car was a grey-violet lump.** Metalness 0.22 against a hot pink/orange
   env map gave it a mid-value shell with no specular structure - six rounds of
   light rebalancing had never produced a single highlight on it.
5. **The mountains were lit cardboard.** The ridge gradient was light at the
   summit and dark at the base, i.e. the opposite of a night silhouette, so
   each ridge read as a flat coloured cut-out pasted over the sun.
6. **The horizon was three disconnected cut-outs.** Sun, ridges and grid all
   met the sky with hard edges and no atmospheric band between them.
7. **The ground beside the road was a dead flat field.** One coarse grid at
   0.04-0.20 alpha covered ~30% of the frame with nothing moving in it.
8. **The result panel was a flat grey card.** No scanlines, no second edge, no
   bloom - it looked like a default dialog dropped on top of a neon game.
9. **Score pops were bare coloured text** floating over the tarmac, which read
   as a debug label rather than feedback.
10. **The menu hid its own hero car.** The panel ran to mid-screen and the
    attract car sat directly behind it, cropped by the panel's bottom edge.

### What changed

**Trail rewritten (1)** - `Trail` is now a real ribbon: 2 vertices per history
point stitched into one strip, every vertex re-projected onto `surfaceY()`
each frame (so it still follows the rise and fall of the road - the bug that
killed R5's strip), faded to black per-vertex. Additive + black = invisible,
so there is no alpha sort problem and no beading. A 64x8 canvas gradient gives
it a hot core and soft shoulders. 26 points, 9 m long, widened with distance.

**Exhausts (2)** - cones deleted, replaced by a pair of soft radial sprites
plus a small white core each, scaled and faded by the same `flameS` curve.

**Car (4)** - `MeshPhysicalMaterial` with clearcoat 1.0 / roughness 0.07 and
envMapIntensity 1.25 on a near-black base (0x140f3c). The car is now glossy
dark paint that catches the magenta horizon as a hard highlight instead of a
grey shell. Canopy same treatment. Body scaled 1.09, headlight pool 0.09 ->
0.17, underglow 0.26 -> 0.34 plus a new magenta pool under the tail.

**Skyline (3)** - facade tile 4x4 -> 8x8 on a 160 px canvas, anisotropy 8,
nearest tower pushed from 62 m to 78 m, vertical window pitch retuned. Windows
now read as windows at every distance.

**Horizon (5, 6)** - ridge gradients inverted (dark summit, hazy base) and the
crest lines made brighter and tighter; a new additive horizon band at z=-1370
ties sun, ridges and grid into one image.

**Off-road ground (7)** - the grid shader gained a fine second lattice, a
travelling light-runner wave and roughly double the near-field alpha.

**HUD (8, 9)** - result panel got scanlines, a second edge line, an outer
bloom and win/lose colour swap; pops are now small chamfered neon plates that
take the score colour as their border, moved up off the car.

**Composition (10)** - menu lens pulled back 4.6 and slid 4.2 sideways (camera
and target together) so the attract car and its trails sit in the clear
lower-right; `CAM_Z` 10.1 -> 9.25 in play, which puts the car ~10% larger.

### Verified
Zero console errors in every run. Menu (car clear of the panel), launch, lane
change, jump, boost, mid-sector, sector-clear panel.

### Still weak - start here next round

* **Hazard readability is still the worst thing in the game.** The barrier gate
  is a small orange ladder that is quieter than the lane dashes; the road
  tarmac is now almost black, which helps the lines but makes distant hazards
  vanish. Hazards need to be the loudest thing on the road.
* **The camera is still very wide.** FOV 68 plus a 20 m road leaves big dead
  corners at the bottom left and right even after the grid work. A narrower
  lens (or a taller road) would compose better.
* **Speed streaks were never verified.** Nothing visible changed on boost in
  any screenshot this round - check that `SLINES` still fire and that they
  read against the new darker tarmac.
* **The magenta trail is much dimmer than the cyan one** with the default
  violet livery; the two should balance.
* **Sector 2-8 got no visual pass.** Traffic, drones, phase walls and the
  Blackout sector were never screenshotted this round.
* **Sound is unchanged** and is still the thinnest part of the game.
* **No touch controls**, no quality guard for weak GPUs (the car now uses
  MeshPhysicalMaterial + clearcoat, which is the most expensive shader in the
  scene - worth watching on integrated graphics).

---

## Older rounds (compressed)

**Round 6 - bugs, controls, camera, game feel.** Engine trails rebuilt (they
had never rendered once), car de-caged and de-metalled, lighting rig reduced
to a hard 3-point setup, camera committed to the car, boost payload doubled,
sector 1 speed curve re-based, orb lines guaranteed reachable, menu compacted.

**Round 5 - full playthrough polish.** Fixed inverted winding in `loft()` (the
root cause of the "muddy pink car" for four rounds), rebuilt hull and tail,
barrier gate -> neon energy fence, dimmed skyline and lamp cones, cut the orb
halo, lane carpet -> lane tracker, softened the crash.

**Round 4.** Chain/near-miss scoring with a x6 multiplier, flawless-run bonus,
distance milestones, sector tags, personal-best tick on the goal bar.

**Round 3 - new content.** Rival traffic, hunter drones, phase walls, shield
and overdrive pickups, sectors 07 Crossfire and 08 Blackout, Time Attack mode.

**Round 2.** Per-sector music moods, level select with stars and unlocks, four
liveries, `#all` unlock hash.

**Round 1.** Core: 5-lane endless highway, lane/jump/boost, gates + sliding
pods + road voids, energy orbs, bloom + grade post FX, Web Audio synth bass,
slow-motion shard crash, localStorage bests.
