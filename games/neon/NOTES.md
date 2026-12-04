# Neon Drift — iteration notes

## Iteration 4 (heavy rework + final polish)

The user called iteration 3 "dogshit". I played ~25 screenshots (start screen, first seconds,
lane change, jump, boost, forced gate / pods / void / gauntlet / slalom, two deaths, game-over
panel, win panel, restart, pause, sector select with progress) and then rewrote whole systems:
the car, the road shader, the city placement, the camera, the FX, the whole progression model.

### The 10 worst problems in v3 (found by playing, not by reading)

1. **The car was still unreadable.** A bright cyan canopy slab on a black hull, with black bars
   (wing, diffuser fins) floating over it and four round "hover pads" that read as wheels. From
   behind it was ~150 px of cyan/white mush. Third iteration with the same complaint.
2. **The game had NO win condition and NO levels.** Endless-only: the only outcome was dying.
   No level select, no goals, no stars, no unlocks — the brief explicitly asks for levels,
   a purpose per level, win + fail, progression and a level-select screen.
3. **Towers stood on the road.** The road sways ±73 units laterally but towers were placed at
   `roadX(s) ± 46…186`, so on a curve a tower ended up a few units from the car and read as a
   black monolith standing in the lane. Two screenshots show this.
4. **The camera swung the car off-centre.** `camX` followed the car but `lookAt` targeted
   `roadX(cs+70)`, so on a curve the view yawed hard and the car slid toward the frame edge.
5. **Death was unreadable.** Pink paper-scrap tetrahedra, a giant white hoop, a full-screen
   orange wash, HUD deleted instantly. In slow-mo (0.20) the flash sprites also smeared into a
   white ball for a whole second. You could not see what killed you or your score.
6. **The void read as "the road is on fire".** A full-width animated orange shader band 17 units
   long plus a huge additive ground decal plus bright lips. After dying in one the screen stayed
   orange. The actual hole was invisible until you were on top of it.
7. **The first 300 m were completely empty** (~7 s of nothing), and orb ribbons were placed in a
   *random* free lane, so a whole run could end with 0 orbs and no feedback ever.
8. **The trail was a broken ribbon.** 13 points reached past the camera; the far points were
   hard-clamped to `CAM_Z-2.2` which produced a thin wire under the car, and once I fixed the
   clamp the ribbon projected into screen-filling sawtooth triangles.
9. **Overhead arches were never updated** (`updateArches` existed but was never called), so they
   sat at the origin; once I called them, `base` put the nearest arch *beside* the lens and it
   became a giant beam across the sky. Arches also shared a `_bq` quaternion with the pylons,
   which rotated the tower crowns into floating slabs.
10. **The start screen was a translucent slab** you could see the game through, it printed the
    controls twice, and the attract camera put the car in the bottom-left corner.

### What changed

**Levels / purpose / progression (new — the biggest change)**
* Seven **sectors**: Warm Up 900 m, Traffic 1600, The Gap 2400, Overdrive 3300, Redline 4300,
  Singularity 5500, plus an **Endless** mode. Each sector adds exactly one new pattern to its mix.
* **Reaching the target distance clears the sector** → win panel, 1–3 stars
  (1 = cleared, 2 = orb goal met, 3 = 1.7× the orb goal), best score per sector, next sector
  unlocked. Fail = crash. `#all` unlocks everything.
* **Sector-select screen** with lock state, stars and best score per cell; ←/→ or click to pick,
  space launches. Saved to `localStorage` under `neonDriftSave4`.
* HUD gained a **goal bar** (sector name, `123 / 900 M`, fill) and the orb chip shows
  `n / goal` and turns gold when the goal is met.
* Pattern spawning is now driven by the sector mix; every pattern rewards orbs in a lane you can
  **actually reach** (`rewardLane` sorts free lanes by distance from your current one, 60 % picks
  the nearest). First obstacle moved from 300 m to 140 m.

**Car** — rebuilt to one rule: *dark faceted hull traced by bright neon edge lines*.
New 10-point loft cross-section (flat underside, flared sides, shoulder, narrow deck), very dark
violet metal with an **equirect env map generated in code** (violet sky, hot magenta horizon,
cyan band) so the facets catch colour; `EdgesGeometry` outline at 0.95 opacity; a flattened dark
glass canopy with a faint cyan edge; two long cyan shoulder lines + magenta low lines; a rear wing
with *visible* supports and endplates; a full-width magenta tail bar; two thruster rings with cyan
cores and short backward-pointing plumes; long hover slits instead of round pads. Deleted: the
backside rim shell (the cyan blob), diffuser fins, haunch boxes, vents, canopy spine, 4 pad halos.

**City / road**
* Towers now sit on a **fixed lateral band** (|x| ≥ 66) instead of following `roadX`, and the road
  sway was cut from ±73 to ±40 with a longer wavelength. A tower can no longer appear on the road.
* Fixed the shared-quaternion bug (`_bq0` identity for towers) and the arch base index.
* Road shader: deeper violet tarmac, thinner transverse ruling, **screen-space-clamped lane dashes**
  (`fwidth`) so they stop being white blobs near the lens, softer edges, dashed cyan lane highlight.
* **Void**: the orange band is gone. Now two dashed orange lines on the road, a real black pit with
  a faint inner glow, hot lips, a **cliff-face quad** hanging off the near lip, and taller beacons
  with glow sprites + beams so it telegraphs from ~120 m.

**Camera** — `camX` follows `roadX + lane*0.85`, look-ahead reduced to `roadDX*26` at z −46, height
2.80, fov 66 (60 on the menu), boost fov +16. The car stays near frame centre through curves.

**FX**
* New **pooled particle system** (300 points, one ShaderMaterial with per-point size/colour/alpha,
  size clamped so nothing becomes a screen-filling blob) used for orb pickups, jumps, landings,
  boost, near misses, the crash and the win burst.
* Crash: 26 **stretched neon shards** with per-instance colour, a small fast core flash, a magenta
  fireball, two ground shockwaves, a point-light burst and 88 particles. Flash/ring timing now runs
  on **real** time so slow-mo cannot smear it into a white ball.
* Trails: 18 points, 0.115 wide, faded out and collapsed **before** they reach the lens.
* Boost: fov +16, camera pull-back, chromatic aberration, radial blur, a cyan edge-glow term in the
  grade pass, a CSS cyan vignette, a shockwave ring and an exhaust particle burst.
* Speed streaks: 70 short thin lines in a 13–33 unit ring around the camera, max opacity 0.55
  (were 90 huge lasers crossing the sun).

**UI** — dead CSS removed; two-screen flow (sector select → run); win and lose share one panel with
a `win` variant, animated stars, goal text and Retry / Next Sector / Sectors; the HUD **dims**
instead of disappearing on death so you can still read your score; hint chip has a background;
"New Record" only shows above 300 points.

**Audio** — kept the engine/wind/music layers, added a `win` fanfare, a boost sub-sweep, and a
shared `tone()` helper; near-miss/orb/land/jump all feed the pooled particles now.

**Test hook** — `window.__neon` now also has `sel(i)`, `win()`, `launch()`, `toMenu()` and
`auto(on)`: a small autopilot that picks a free lane and jumps gaps. **It cleared sector 1 twice
(900 m, 12 orbs, 1637) and survived 1420 m of sector 3**, which is how I verified the level design
is actually survivable rather than just plausible.

### Verified with shot.mjs
Start screen + sector select (locked / unlocked / with stars), first seconds, lane change, jump,
boost, gate, pods, slalom, gauntlet, void approach and void death, crash explosion, game-over
panel, win panel with 2/3 stars, retry, next sector, sectors menu with progress, pause, `#all`,
and a 3-second frame count: **60.3 fps**, **zero console errors** in every run.

### Still weak — start here next iteration

* **The car is good but not great.** The silhouette finally reads (dark hull, cyan outline, wing,
  tail bar), but from directly behind the two thruster rings still look like eyes and the canopy is
  a shapeless dark lump. It wants a proper low-poly nose/canopy split and maybe a visible cockpit
  silhouette.
* **No touch / gamepad controls**, and no quality guard — bloom + the zoom-blur pass are a fixed
  cost. Fine at 60 fps on this machine, untested on a phone.
* **Sound is still the thinnest part.** One engine drone, one wind layer, one 4-voice loop that
  never changes between sectors. No tyre/skid layer on hard lane changes, no distinct sound per
  hazard, no music variation.
* **Difficulty is still tuned by reasoning, not by feel.** The autopilot proves the sectors are
  *survivable*, not that they are *fun*. The slalom and gauntlet at sector 5–6 speeds have not been
  played by a human. Orb goals (8/16/24/32/40/50) are guesses.
* **The void is better but the pit itself is still subtle** — the beacons and warning lines carry
  it, and the cliff face only really reads inside ~30 units.
* **Replay depth is shallow**: stars + best score + unlocks, but no ghost, no daily, no combo
  leaderboard, no cosmetic unlocks (the car never changes).
* **Sector 2 and 3 feel similar** — both are gates + pods, the only difference is density and the
  void. One more distinct idea in the middle sectors would help the curve.
