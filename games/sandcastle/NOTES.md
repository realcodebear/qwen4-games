# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. Crabs, hermit crabs, gulls, armoured **shellbacks** and
tunnelling **sandworms** burst from burrows and march on your sandcastle; you place sand walls,
bucket cannons (water drops), beachball mortars (AoE), shade parasols (slow), **sun ray lenses**
(continuous armour-piercing beam) and **crab traps** (ground snares) to stop them.
Fixed self-framing orbit camera over a fully 3D island.

- Hook (10 s): burrows rumble + spit sand the moment the beach loads, a build countdown runs, and you
  can call the wave early for bonus shells. INCOMING previews the next wave.
- Core loop: **12 beaches**, 3-6 waves each, shell economy, 3 tower upgrades, 1-3 stars by castle HP.
- Debug hashes: `#all` unlock, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, place, give, spawn, skip, win, lose, state, towers, foes, beam, proj, fitdbg, sx, setel).

## Rounds before marathon-sandcastle-R07
- **R00** built the game (3 towers, 4 enemies, wall-blocking AI, predictive lobs, pooled
  particles/chunks/rings/floats, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop).
- **R01** bugs + feel: camera rig, sticky build selection, tower select/upgrade/sell/pause/2x,
  ghost footprint + range + keep-out, HP bars, occlusion markers, bigger models, sky dome.
- **R02** art direction: shader ocean, sand + bump map, warm sun + PMREM env, ACES, rebuilt
  castle/palms/burrows, signboard HUD.
- **R03** content: shellback + sandworm; sun ray beam + crab trap; beaches 9-12.
- **R04** fun/depth: tower unlock curve, score + medals + GOLD badge, mission strip, ambience bed.
- **R05** real terrain mesh, sea depth ramp rewrite, end screens + menu scrims, enemies +35 %,
  score re-weight, beach 1 retune, INCOMING chip.
- **R06** camera rewritten (ellipse fit, no enemy pumping, `setLift` view offset), sea shader
  de-scratched, Sand Wall rebuilt as a sand-block rampart, sun-ray beam turned into a shader,
  placement feedback strengthened, HUD decluttered, title screen rebuilt, looping win FX.

## Round 7 (this round) — art direction: the island was a coin
### The 10 worst problems I saw in shot.mjs screenshots
1. **The island was a perfect flat coin** — circular silhouette, zero relief. Read as a plate.
2. **No horizon in play.** The frame only reaches d≈42, the sea haze started at d=34 and the
   islets sat at r=100-140, i.e. permanently off screen. The scene floated in a tank.
3. **The far sea looked like brushed metal / marble veins** — smooth diagonal swell smears plus
   white fbm blobs smeared over the open water.
4. **Flat, washed-out lighting**: everything in one pastel value range, faint shadows, no warm/cool
   separation. Looked like a clay render.
5. **The beach was barren**: 6 identical palms crammed on the far shore, plastic pink starfish,
   no rocks, no grass, no wet-sand band, empty near half.
6. **Shellback = chrome ball, sandworm = brown caterpillar, crab = plush blob.** Cheapest assets
   in the game and the ones you look at most.
7. **The end card cropped the island** at the bottom of the frame; the panel sat on empty water.
8. **Burrows and the crab trap looked identical** (white-rimmed dark holes).
9. **HUD**: small generic cards, unstyled shell/streak/music/speed cluster, no wave progress.
10. **Tower silhouettes** were mush at play distance (bucket = paint bucket, sun lens = gold hoop,
    mortar hidden behind the parasol).

### What changed this round
- **The island is no longer a circle.** `coastR(a)` = R0 + a normalised 4-sine wobble (±0.88) and
  `terrainY` adds a belt of 14 deterministic dune blobs outside the build ring. The bays/headlands
  are visible on every side now and the silhouette finally reads as an island.
- **The sea shader shares the coastline** through a 256x1 `DataTexture` (`uCoast`/`uAmp`): depth
  ramp, breakers, wash and a new permanent waterline "lace" of foam all follow the bumpy coast
  instead of a perfect circle. `uR` is now `ISLAND_R+0.35` so foam hugs the actual waterline.
- **Sea re-graded**: higher-frequency swell + a mid-distance chop term (the whitecap experiment
  made marble veins and was removed), sparkles toned down, haze ramp moved to d=25..54 so the top
  of the frame is a real bright horizon band.
- **Fog is now islet-only** (47..98). It was set to 15..58 first, which fogged the *entire beach*
  to pale blue — the camera is only 21-44 units from the island. This one cost a whole iteration.
- **Islets moved into the visible band** (r=45..84, smaller, hazier, greener). At r=100-140 they
  were never on screen; in the play camera they must live at r<60.
- **Terrain vertex colours** now follow the coast, not absolute radius: sun-bleached dune crests,
  scrub green in the hollows, a wider dark **wet-sand band** at the tide line, darker sub-shale
  colours so the shallow shelf stops reading as more beach.
- **Palms are placed from the coastline** (`coastR(a)-2.5`) so they always stand on the back beach
  instead of floating on a dune or sinking into the surf, and there are 7 of them.
- **End camera** pulled back to 43 with lift -40: the whole island now sits in the lower half
  behind the card instead of being cropped by the bottom of the frame.
- **Menu blur removed.** `#menu` had `backdrop-filter:blur(2px)`, which blurred the *entire* frame
  behind the title — the first thing a player saw looked out of focus. The gradient scrim alone is
  enough separation, and the intro copy was shortened so it no longer wraps mid-sentence.

### Still weak (honest list for round 8)
- **Enemy models are untouched and are now the weakest thing in the game**: the shellback is a
  chrome sphere, the sandworm a brown caterpillar, crabs plush blobs with googly eyes. This is the
  single biggest remaining art win — merge each enemy into one baked mesh (also kills the ~590
  draw calls) and give the shellback real armour plates and the worm segmented jaws.
- **No props on the beach**: still no rocks, sea grass tufts, driftwood, tide pools or coral. The
  dunes are bare. A second instanced decor pass (rocks + grass + shells on the dune belt) would
  do more than anything else on the island.
- **Lighting is still soft**: the sun is 2.15 with a .80 hemisphere and four fill lights, so the
  scene sits in one value range. Needs a harder key, longer shadows and a cooler sky fill.
- **HUD got no work this round** (problems 8, 9 and 10 above are all still open): build cards are
  generic, there is no wave-progress readout, and the trap still looks like a burrow.
- **The sea's whitecap/chop is tuned by eye at one camera distance**; on the menu/end camera the
  open water is still a bit noisy.
- **Dunes are smooth gaussian blobs** — they read as dough. A ridged/noise crest would be better.
- Camera fit still uses hardcoded 15.3/13.2/9.6; with the new coast the widest headland can touch
  the frame edge. Should be derived from `coastR`.
- Balance of beaches 9-12 still untested at real time; no wave-intensity audio or boss sting.
