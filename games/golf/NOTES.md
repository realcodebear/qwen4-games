# golf — NOTES

## Iteration 8 (R04 — FUN & DEPTH: a collectible goal on every hole + unlockable gear)

Focus this round: **fun, depth, reasons to replay**. Everything from R03 still works.

### The 10 worst problems seen while playing (~20 screenshots: menu, holes 1/2/3/6/8/9, aim, sink, level select, win)
1. **Nothing to do on a hole except reach the cup.** Hole = "putt, sink, next". No objective,
   no chase, no reason to replay a hole you already beat. This is the biggest fun problem left.
2. **No rewards beyond a star count.** Nothing unlocks, so there is no "one more run".
3. **No per-hole completion state for a side goal** — the save file only knew strokes and stars.
4. **The boulders were white plastic umbrellas** on the horizon (smooth-ish icosahedra, bright,
   lit by a hot key) — the worst-looking thing in every shot, called out in R03 too.
5. **The Earth was ~60 px** and sat behind the HUD; making it bigger then pushed it under the
   top-right scorecard panel.
6. **Shard ground decals were created at the world origin** (added to `courseGroup` without a
   position) so three gold rings sat stacked at 0,0,0 on every hole.
7. **A tall gold "beacon column" over each shard read as a gold bar floating in the sky** above
   the fairway — worse than no marker at all.
8. **Hole 1 could only place ONE shard**: the placement grid was 3x2 tiles per platform and the
   tee/cup/bunker exclusions ate every other tile, so single-platform holes had no spread.
9. **Picking up a shard fired the 8 m sink light pillar** — a light tower over the course for a
   20 cm gem.
10. **Level-select polish**: locked cards said "LOCKED" twice, and the gear requirement labels
    ("3★ + 9◆") were clipped under the tile by the footer.

### What changed
- **MOON SHARDS — a new goal on every hole.** `plat()` now records its rectangle; `placeShards()`
  tiles every platform with a 5x3 grid, rejects tiles inside a bunker / ice patch / bounce pad /
  wormhole or too close to the tee and cup (with three relaxation levels so a one-platform hole
  still gets three), then picks the three tiles that are **furthest apart** — which also puts one
  on each island of a multi-platform hole. Tiles inside a **wall** or a **gravity well** are
  rejected too (hole 7 was hiding one inside its divider). Each shard is a spinning gold octahedron with a soft
  shell, a halo, a ground ring and a short shaft. Roll over one: spark burst, dust, a shockwave
  ring, hit-stop, fov kick, screen shake, a two-note chime and a HUD tick.
  Verified: hole 1 `[[0,-2.2],[0,0],[1.1,2.2]]` and a single putt picked up 2 of 3.
- **Shard sweeps are celebrated**: all three on a hole fires a second gold confetti wave, a
  bloom punch and a rising arpeggio on the sink, and the result card says so.
- **Persistence**: `moongolf-prog` now stores `sh` (best shards found per hole), saved the moment
  one is picked up, so an abandoned hole still counts. Level cards show `◆◆◇`, the footer shows
  COMPLETED / ◆ / ★ / SWEEPS, the round-end card shows shards recovered, and the menu chip does.
- **SIX UNLOCKABLE BALL SKINS** (`GEAR`), each with its own ball colour, emissive, glow colour and
  **trail hue** (`trailHue` now drives the trail's HSL instead of a hard-coded 0.9). Earned with
  ★ stars and ◆ shards; a "NEW GEAR UNLOCKED" toast + 3-note fanfare fires the first time one is
  available; the picker lives at the top of the level-select screen and is saved to localStorage.
- **Horizon rebuilt**: the rocks are now flattened, strongly jittered low-poly slabs in dark
  basalt (`0x4a4754`, envMapIntensity 0.12) with tetrahedron chips stacked on some of them and
  cast shadows — they read as basalt fields, not mushroom caps.
- **Earth** is 1.5x bigger and re-anchored to the top-CENTRE of the frame (azOff 0.11) on every
  hole, clear of both HUD panels.
- Sink beam is now opt-in (`ringFx.fire(p, beam)`); level-select tiles no longer double-label.

### Still weak (honest — the next round starts here)
1. **Shards are optional, so most players will ignore them.** They need to *matter*: a shard
   refund (−1 stroke), a shard-gated gate, or a "SHARD RUSH" mode where the shards ARE the score.
2. **Still one mode.** No time attack, no seeded daily hole, no endless/arcade variant.
3. **The gear is cosmetic only.** A ball that behaves differently (heavier, bouncier, grip on ice)
   would make the unlocks gameplay, not wallpaper.
4. **Holes 6-9 are still long rectangles** with props in them; only 2-5 and 8 have islands.
5. **The regolith still tiles visibly** at low angles and is still more lavender than grey; the
   rocks are now so dark they nearly disappear into the plain at distance.
6. **The Earth is anchored per-hole but the camera orbits**, so on long holes it still drifts
   behind the top-right panel.
7. **The follow camera zooms in very hard** on the last few metres (hole 1 shot above: the course
   is cropped at the left edge). It should hold more of the hole in frame.
8. **No music**, just an ambient pad and SFX.
9. **Adaptive quality still missing** (2048 shadows + bloom + a 460-step preview per frame), and
   the shard loop adds per-frame work that has not been profiled.
10. **Difficulty is still unvalidated** — pars for 6-9 are guesses and no playtest data exists.

---

## History (earlier rounds, summarised)

### Iteration 7 (R03) — new content
Five new mechanics that the shot preview simulates for free (frost patch, tuned bounce-pad
catapult, gravity well with a ground decal, sweeper arm collider, linked wormholes), four new
holes (6 FROST RUN, 7 SINGULARITY, 8 CHAIN REACTION, 9 WORMHOLE NINE — now nine, par 30), a level
select with per-hole best/stars/locks, per-hole persistence, a solo-hole result card, and all
menu copy derived from `HOLES`.

## History (earlier rounds, summarised)

### Iteration 6 — art direction: lighting, materials, colour, set dressing, HUD
Image-based lighting (hand-painted lunar equirect → PMREM), the Moon made into real ground
(lighter warm regolith, crater normals, maria, haze, contact shadow + anti-grav ring under
every course), set dressing grounded on the regolith (`sceneryGround`) with a ribbed habitat,
a gold-foil lander, a solar farm and a lattice relay tower, the blocking arch replaced by a
low start gate at the tee, Earth rebuilt (continents, clouds, terminator, atmosphere, city
lights, fixed world direction), soft round star sprites, pastel turf + plated lavender hulls
+ cream sand, the cup rebuilt as a recessed well with a crescent pennant, paper confetti,
subsampled aim beads, dust puffs that actually update, tighter camera fit, redesigned HUD.
Its own weak list is folded into the one above.

### Iteration 5 — bugs, controls, camera, game feel
Ground collider fixed; Earth re-anchored as a world landmark; the Moon surface built; the
camera rewritten around one rule (ball + pin always in frame, analytic fit); the aim rebuilt
in screen pixels with a power dial and a live REACHES/PIN readout; physics retuned so a putt
settles in ~2.5 s; sand bunkers; sink toned down; hole 5 rebuilt; dust VFX; new HUD.

### Iteration 4 — framing, world dressing, physics + feedback
Per-hole framing solved analytically (`laneYaw`), x-ray decor, hole 4 rebuilt with a visible
entry gate, stroke budget + scorecard fixes, dedicated menu camera.

### Iteration 3 — camera rewrite, juice, replay depth
`camCollideDist`, hit-stop / fov punch / squash, multi-bounce preview, loop fixed, localStorage
best round + per-hole stars, hole 2 and 5 readability, near-miss feedback.

### Iteration 2 — art direction, camera, feedback
Neon-lunar palette, turf/hull textures, lighting rig + bloom, sky/stars/nebula/Earth, analytic
camera fit, real shot preview, cup + pin marker, windmill rebuilt, physics refactor, new HUD.

### Iteration 1 — first build
Moon theme, 5 holes, windmill / loop / mover, audio and particles.
