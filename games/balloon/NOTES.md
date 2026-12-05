# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
Fly eleven paper-cut canyons: thread the stone, ride the thermals, scoop embers, fly the golden
gates, dodge windmills / fire vents / hunting wisps, light the beacon. 3 stars + a letter rank and
a best score per canyon, 4 balloon skins in localStorage. `#all` unlocks everything, `#lvN` jumps to
a canyon, `#autoN` runs the dev autopilot (it prints WIN/LOSE). `window.__eb` exposes
startLevel / P / course / scene / world / st for testing.

## Old rounds, summarised
- **R1** — was unplayable; became a real game (flight model, camera, menus, juice, HUD, skins).
- **R2** — art direction: rock system, valley floor, cloud ceiling, thermal shafts.
- **R3** — new content: fire geysers, windmills, golden gates, hunting wisps; 11 canyons; pause.
- **R4** — beat-based course generator (12 beats), parallax walls, score + rank, wind + music bed.
- **R5** — colour/contrast pass: one warm sandstone tint, fog pulled in, dry vegetation,
  de-quilted floor, mesa buttes drawn into the wall texture.

## Round 6 (this round) — the canyon became real 3D, and the frame got fixed

### The 10 worst problems, all seen in screenshots
1. **The near "canyon wall" was one flat textured plane** with a razor-straight top edge. It filled
   ~35% of the frame as a featureless brown slab. Six rounds of texture tweaks could not fix what
   is a structural problem: a plane has one value and no silhouette depth.
2. **The stone obstacles read as WOODEN CRATES.** `stoneTexture` drew 40+ full-width horizontal
   bands — the definition of planks — and the UV scale (2.4 world units/tile) made them fine and
   regular. Every pillar looked like plywood furniture.
3. **`stoneTint` mixed `T.hills[0]` into the rock**, and the day/warm/amber themes carry GREEN and
   grey hill colours. Every plateau and pillar came out grey-green or grey-blue — the mid-ground
   literally looked like icebergs.
4. **The mid plateaus were blown out to white.** `MeshLambertMaterial` under sun 2.4 + hemi 1.7 with
   an albedo of 0.6 saturates to paper white, so the biggest shapes in the shot were valueless.
5. **The camera wasted the top 40% of the frame** (`ceiling + 4.2` fit margin, `wantY` weighted only
   0.72 toward the balloon, lookAt +2.6) so the flight lane sat in the bottom quarter.
6. **A crash could erase the whole run.** Checkpoints are 95 m apart; if `clearSpot` failed within
   26 m of `P.x-13`, `relocate()` teleported you back to the last checkpoint — 70 m lost, scenery
   visibly rewound, and the progress bar went backwards.
7. **Fog was a wash, not a depth cue** (38→196). Everything past z=-40 went pale lilac, including
   the rock, so nothing had air separation.
8. **The ground still read as a patchwork of tiles.** 22x3 repeat of a 512 px texture over 530 units
   plus a bright blue "river" band that repeated three times as a straight bright line.
9. **Vegetation was still green** in the day theme: `scrubCol` / `leafCol` / bush colours all lerped
   18-22% toward `T.hills[1]` (green) and were only multiplied by 0.70-0.80, which the 2.4-intensity
   sun undid.
10. **Nothing conveyed speed.** The parallax planes are far away, so the first ten seconds of flight
    felt static — no motion cue at all near the lens.

### What changed
- **The canyon is now real geometry.** New `mkMesas()` in `buildWorld` builds one eroded butte
  (a 7-sided frustum, per-vertex hashed radius jitter, flared base, stepped ledges, flat cap) and
  instances it in **three parallax layers**: hazed tall plateaus at z=-62, dark shoulders at z=-24,
  a near dark skirt at z=-14. They are `MeshLambertMaterial` with the rock map, so the sun lights the
  west faces and the east faces fall into shadow. The flat near wall plane is gone.
- **`stoneTint` is now theme-independent** warm sandstone with explicit night (blue-lifted) and
  storm (slate) branches, so no theme can turn the rock green or grey.
- **Obstacles are deliberately the darkest, coolest thing in the mid-ground** (x0.26, lerped 42%
  toward violet `#33203f`, emissive 0.55) against pale lit plateaus. A pillar now reads as a threat
  instantly instead of blending into the background.
- **`stoneTexture` rewritten**: mineral blotches, broken wavy strata (never full width), vertical
  fractures, pitting and speckle. UV scale 2.4 → 4.2 world units/tile.
- **Camera re-fit**: margin `ceiling + 1.6`, `wantY = P.y*0.80 + ceiling*0.11`, lookAt +1.4. The
  corridor now fills the frame and the empty-sky band is gone.
- **Crash setback is capped and smart**: `relocate()` now walks back from the death point in 1.5 m
  steps up to 44 m and stops at the FIRST clear spot; the 95 m checkpoint is only a last resort.
- **Fog is a depth cue** (52→250, x0.80): the flight lane is untouched, only the far plateaus haze.
- **Ground de-tiled**: per-vertex large-scale value drift (two sine bands along x, ~150 m and ~450 m
  wavelength) baked into the existing vertex-colour loop, repeat 22x3 → 11x2, river faded to a warm
  sand bar at 0.17 alpha.
- **All vegetation pulled to dry khaki/olive** (hills influence 0.05-0.06, multiplier 0.48-0.52).
- **New speed streaks**: a pooled 40-instance additive `InstancedMesh` of thin quads that recycle in
  a box ahead of the camera and whip past at 2.1x flight speed, opacity scaled by level speed.
- **Night is playable**: `stoneTint` night branch lifted, obstacles get x0.60 + emissive 0.85, and
  the near/skirt mesa layers get a 2.3x night boost so NIGHTFALL is no longer black-on-black.

### Verified this round
Canyon 1 autopilot **WIN 37.4 s**, 6/7 embers, 1/1 gate, score 2321, rank S, **60 fps**, three
stars, best score written. Canyon 2 and canyon 7 (NIGHTFALL) played through; start screen, level
select, attract camera, win panel and RETRY all exercised. **Zero console errors** on every run.

### Still weak (start the next round here — be blunt about it)
- **The palette is now too monochrome brown.** Every layer — floor, plateaus, pillars — is the same
  warm hue at slightly different values. It reads better than round 5 but it needs ONE cool accent
  (a blue-violet shadow tone in the plateaus, or a teal sky) to stop it being a brown soup.
- **The butte texture reads as faint wood grain** at some angles. The rock map needs to be less
  striated and more mottled, and the mesa UVs need to not align with the horizon.
- **The obstacle "table" silhouette**: `gpillar`/`hang` add a wider cap box (`hw*1.32`) that makes a
  rooted pillar look like a table or stool. Needs a proper eroded cap or none at all.
- **The camera still leaves ~15% dead sky** in the low-ceiling canyons and the balloon sits left of
  centre with a lot of empty lane ahead; a slight look-ahead bias and a lower fov would help.
- **Difficulty is still harsh early**: the dev autopilot lost 2 hearts in the first 12 s of canyon 2.
  The first 3 beats of every canyon should be free of hazards.
- **Death feedback still never says what hit you** (vent? blade? wisp? stone?).
- **The balloon is still a striped sphere + bucket** with one cone flame — the one object never
  art-passed. No gores, no load-bearing cables, no downwash on the ground when you burn low.
- **No geyser roar or wisp hum**; hazards are silent.
- **No endless / bonus mode** — a finished canyon has no reason to replay beyond the best score.
- **~145 lines of dead legacy layout code** are still behind `if(false&&idx===N)`. Delete them.
