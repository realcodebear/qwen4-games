# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
Fifteen paper-cut canyons PLUS an endless mode, **THE DRIFT**. Fly the stone, ride the thermals,
scoop embers, thread the golden gates, dodge windmills / fire vents / wisps / carrion crows /
kiln fireballs / dust devils, and light the beacon. 3 stars + a letter rank + a best score
per canyon, 4 balloon skins and a separate endless best-distance record in localStorage.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO for testing.

## Old rounds, summarised
- **R1** — was unplayable; became a real game (flight model, camera, menus, juice, HUD, skins).
- **R2** — art direction: rock system, valley floor, cloud ceiling, thermal shafts.
- **R3** — new content: fire geysers, windmills, golden gates, hunting wisps; 11 canyons; pause.
- **R4** — beat-based course generator (12 beats), parallax walls, score + rank, wind + music bed.
- **R5** — colour/contrast pass: one warm sandstone tint, fog pulled in, dry vegetation.
- **R6** — the canyon became real 3D instanced buttes; camera re-fit; capped crash setback; speed streaks.
- **R7** — art direction round: stone fBm texture, cool accent light rig, 3-layer aerial perspective,
  the balloon rebuilt (lathe profile, gores, crown, cables, burner, flame), sky de-striped.
- **R8** — new content round: crow flocks, kiln statues + fireballs, dust devils; 4 new canyons (15
  total); **THE DRIFT** endless mode; deaths now name themselves; hazard voices; fairer openings.
- **R9** — readability + juice: rings shrunk to readable bands, `#floorshade`, toasts moved out of the
  play area, HUD consolidated into one panel, best-score chip, combo drain bar, loss panel names the
  killer, camera pulled back, ember targets retuned.

## Round 10 (this round) — FULL-PLAYTHROUGH POLISH

### The 10 worst problems, all seen in screenshots
1. **No post-processing at all.** Embers, gates, the beacon, fireballs and the burner were flat
   yellow shapes pasted on rock — the single biggest "2012 web game" tell left (flagged in R9).
2. **The deadly stone was the DARKEST thing on screen** (multiplier 0.19) — the same value as the
   background buttes, so you could not tell which silhouette was solid. Every crash in canyon 1 was
   "I did not see that".
3. **No edge language.** A paper-cut game with no paper-cut edges: nothing separated from anything.
4. **The cloud deck (the ceiling = a gameplay boundary) was a blown-out white wash** across the top
   of the frame, and it bloomed into mush the moment bloom existed.
5. **The windmill was a plank.** A 0.72-tall box scaled to 6 units long: a popsicle stick with a
   ball on it, in a hazard that kills you.
6. **The golden gate glow was a fuzzy ball**, not a ring — the halo texture had a filled centre and
   was scaled so the ring landed outside the torus.
7. **The goal beacon was a lollipop**: a pale torus on a stick, at 42% of the ceiling, that read as
   a broken decoration rather than the finish line.
8. **The fog was too close and too light** (52→250 at 0.80), so every mid-ground object turned into
   the same flat pink slab and the whole frame lost its value range.
9. **The bottom UI was two opaque bars** (flight path + a full-width control strip) that never went
   away, plus a 42%-tall floor shade on top of them.
10. **The toasts were still a 27 px headline** dropped into the top fifth of the frame.

### What changed
- **Post chain**: `EffectComposer` → `RenderPass` → `UnrealBloomPass(0.55, 0.48, 0.94)` →
  `OutputPass` (tone map + sRGB) → a custom **grade pass**: warm lift in the highlights, a cool
  violet push in the shadows, a 0.30 S-curve, +14% saturation, a vignette and animated film grain.
  Bloom threshold is high on purpose so only real emitters (embers, gates, fire, the beacon) glow.
  Resize updates both the composer and the bloom pass.
- **The readability rule, stated in the code**: the canyon BEHIND the lane is dark and cool, the
  stone that KILLS you is the brightest warm thing in the frame and wears an ink outline.
  Obstacle pillars went 0.19 → 0.74 with a warm emissive; boulders 1.00 → 0.80; the near buttes
  0.21 → 0.30 and the skirt 0.11 → 0.17; the mid plateaus 0.96 → 0.74 and were pushed cooler.
- **`outlineMaterial()` / `outlineOf()`** — a back-face shell pushed out along the vertex normals
  (works with `USE_INSTANCING`), one extra draw call, no per-frame cost. Applied to the merged
  obstacle stone, to the instanced boulders and to the mill blades.
- **Cloud deck rebuilt as a ceiling**: crowns 0xfff0d8 → 0xd8a684, undersides deepened to 0x5c3f74,
  and the per-row lerp pushed down so the near row is shadow and only the far crowns catch light.
- **Mill sails**: an extruded tapered sail + spar + four cross slats, dark wood, ink-outlined, with
  the existing gold tip lamps marking the sweep.
- **Gate halo** texture rebuilt as a clean double-band ring (the filled centre removed) and the glow
  scaled to sit on the torus.
- **The beacon is now a summit cairn**: three outlined stone drums, a bronze brazier, a 14 m fire
  column, a light shaft climbing to the deck, a golden hoop at 56% of the ceiling and two red
  pennants. Its light and flame pulse, and both get brighter once you have every ember.
- **Fog** pulled back to 78→330 and darkened to 0.66, so the mid-ground keeps its colour.
- **UI**: toast down to 21 px at 13% height, the control strip dropped to 46% opacity and it now
  fades out 7 s into every run, and the floor shade thinned to 32% / 0.55 max.

### Verified this round
Start screen, canyon 1 open / flying, THE MILLS (9) with the new mill + gate + beacon, CROW FLIGHT
(12), canyon 15, THE DRIFT HUD, the win panel and the loss path. **Zero console errors** on every
run, 60 fps reported throughout.

### Still weak (start the next round here — be blunt about it)
- **The palette is still one hue.** Almost everything is maroon/violet/amber. The grade helped, but
  there is still no cool accent anywhere in the mid-ground: one genuinely blue-violet element per
  canyon (a cold shadow face, a moonlit rock layer, a blue thermal) would break the monochrome.
- **The valley floor is still a flat plane.** The bottom 20-25% is a smooth orange sheet with
  scattered pebbles. It needs dunes, dry washes, a river bed or scree fans with real relief.
- **The far wall is still a painted plane.** `mkWall` at z=-96 is a flat textured quad with
  horizontal strata; up close it has no silhouette. It should be instanced rock like the mesas.
- **The dust devil still reads as translucent plastic** and **crows still read as bats** (R8, R9
  notes, both untouched). The kiln statues are still bowls on pedestals.
- **THE DRIFT is still not truly endless** — the course is generated once for 1150 m.
- **No music variation**: one pentatonic bed for every canyon and the drift.
- **The ~140 lines of dead `if(false&&idx===N)` legacy layout code are still in the file** (R7 note).
- **The floating score text (`+3 x3`) still spawns at the pickup point**, i.e. on top of the balloon.
- **The difficulty curve is still tuned by number only** — no human playtest data beyond the dev
  autopilot. Canyon 1-3 may still be too easy to matter, 11-15 possibly unfair.
- **The UI is still purple-magenta cards on a warm sandstone world.** The in-game HUD is fine now,
  but the menu / level-select / result cards clash with the game's own palette.
