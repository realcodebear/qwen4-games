# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. Crabs, hermit crabs, gulls, armoured **shellbacks** and
tunnelling **sandworms** burst from burrows and march on your sandcastle; you place sand walls,
bucket cannons (water drops), beachball mortars (AoE), shade parasols (slow), **sun ray lenses**
(continuous armour-piercing beam) and **crab traps** (ground snares) to stop them.
Fixed self-framing orbit camera over a fully 3D island.

- Hook (10 s): burrows rumble, crabs pop out, you slap your first cannon into the sand.
  Build countdown + "call wave early for bonus shells".
- Core loop: **12 beaches**, 3-6 waves each, shell economy, 3 tower upgrades, 1-3 stars by castle HP.
- Debug hashes: `#all` unlock, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, place, give, spawn, skip, win, lose, state, towers, foes, beam, proj) drives shot.mjs.

## Rounds before marathon-sandcastle-R03
- **R00** built the game (3 towers, 4 enemies, wall-blocking AI, predictive lobs, pooled
  particles/chunks/rings/floats, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop).
- **R01** bugs + feel: real camera rig, sticky build selection, tower select/upgrade/sell/pause/2x,
  ghost footprint + range + keep-out, HP bars, occlusion "!" markers, bigger models, sky dome.
- **R02** art direction: ocean is now a shader (depth ramp, breakers, wash, glitter), 512 px sand +
  bump map, damp-sand gradient, warm sun + PMREM environment, ACES, rebuilt castle/palms/burrows,
  "beach signboard" HUD, edge-only vignettes.

## Round 3 (this round) — NEW CONTENT
### The 10 worst problems I saw in shot.mjs screenshots
1. **Only 4 towers and 4 enemies, and nothing new after beach 3** — the whole back half of the
   campaign was the same fight with more bodies. This was the brief's focus and the biggest hole.
2. **Camera cropped the island.** The near shore bled under the build bar and the fit allowed the
   island to be cut off left and right, so half the play area (and every burrow on the sides) was
   off screen. Framing read as "broken coin", not "beach".
3. **Burrows still read as coffee bowls / bagels**: a pale cream torus on a cream mound.
4. **The sun ray did nothing visible for its first hours**: the beam meshes were created but never
   added to the scene graph, so the tower silently deleted crabs with no beam on screen.
5. **Beam world/local mix-up**: even once parented, the beam was positioned with world coordinates
   inside a 1.3x-scaled group, so it pointed from the wrong place.
6. **Sandworm was invisible.** Sinking it 0.62 under a 0.6-radius body put the whole model below the
   sand: the enemy that "ignores your walls" was literally unseeable.
7. **Crabs had no walk**: legs never cycled in Z, no body roll, so they slid across the sand.
8. **The sea was a flat pale fill at gameplay distance** with big soft noise blobs and one fat white
   halo ring; no caustics, no crests, the water read as sky-blue paper.
9. **End panel was bare text floating over the scene** (and `DBG.lose()`/`#lose` showed the WIN
   panel because `loseLevel()` never zeroed the castle HP).
10. **Level select gave no idea what a beach teaches you**, and the build bar's 4 fat cards did not
    scale to 6 towers (text wrapped, keys stopped at 4).

### What changed
- **Two new enemies.** `shell` **Shellback** — slow, 115 hp, iron shell dome with ridges/rivets/spikes,
  60 % armour: water drops are reduced to a spark + "clank" + metallic ping, mortar splash only
  45 % resisted, traps 35 %. `worm` **Sandworm** — a 7-segment ringed worm with a toothy mouth that
  **tunnels** (ignores walls, 30 % damage taken, 1.22x speed, sand-wake particles + damp decals),
  then **bursts out** 6.4 m from the castle with a sand explosion, chunks, ring, shake and thump.
- **Two new towers.** `sun` **Sun Ray Lens** (130): tripod + brass ring + glass lens that tracks the
  target and fires a continuous additive beam (heat ramps up, impact flare, sparks, scorch tint on
  the target, smoke). Ignores armour entirely. `trap` **Crab Trap** (40): a shell-ringed sand pit
  that does not block, bites the first ground enemy that crosses it for 34 + a 55 % snare, has 6
  charges (+2 per upgrade), snaps its pincer shut and greys out when spent.
- **Four new beaches (9-12)**: Shellback Beach (ARMOR), Under the Sand (WORMS), Low Tide Raid
  (EVERYTHING, 8 burrows), Kraken Tide (FINAL, 3 kings + worm swarm, 6 waves). Old beaches 1-8
  untouched. Level cards now name the new threat; menu text and wave subtitles know the new types.
- **Camera re-fit**: far shoreline must always be in frame, elevation 47°, focus drift halved,
  frame bounds tightened so nothing hides behind the HUD — the whole island and every burrow now
  stay on screen.
- **Sea**: fine two-layer crests instead of blobs, shallow-water caustics, thinner breakers and a
  thin wet lip instead of a fat white halo, deeper blue ramp.
- **Burrows rebuilt** (warm dug-up sand, dark funnel, crumbled lip, thrown clods), **walls** got a
  darker packed-sand tone so they read against the sand, **crabs** got a leg stride + body roll +
  shell bob, **status tints** (icy blue when snared, scorched orange when burned).
- **HUD**: 6 build cards with new icons and keys 1-6, sun/trap stats in the tower panel, and a real
  cream "signboard" card for the win/lose panel with restyled stats.
- Verified with shot.mjs: menu, level select (12 beaches), build, wave combat, beam burn, worm
  burst, trap snap, win panel and lose panel — **zero console errors**, 60 fps.

### Still weak (honest list for round 4)
- **Draw calls climb to ~800 with a big wave.** Every crab is ~20 separate meshes. Merge the static
  crab/gull parts into baked meshes (keep legs and claws separate) — this is the top perf task.
- **The parasol is still a flat pink pinwheel from above** and the mortar still reads as a yellow
  bucket; both need silhouettes that survive a 45° top-down view.
- **The whole palette is cream-on-cream.** Sand, castle, walls and burrows sit within a few
  values of each other; the castle needs a stronger accent and the sand a bit more saturation.
- **No ambient sound**: no surf loop, no wind, no music — every event is still a short blip.
- **Balance is untested in real time.** Headless Chrome runs at ~50 % clock, so I tuned the
  shellback/worm waves down blind; a real 2x-speed playthrough of beaches 9-12 has not been done.
- **The worm's tunnel phase has no telegraph on the sand** other than particles — a visible moving
  ridge or a shadow line under the sand would make it fair.
- **Star thresholds are still trivial** on beaches 1-4 and the trap has no "reload" mechanic.
- **New towers are available from beach 1**, so beaches 9-12 introduce them as enemies rather than
  as rewards; a proper unlock curve (or per-level tower restrictions) is still missing.
