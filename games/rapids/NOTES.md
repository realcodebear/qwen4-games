# RAPIDS — whitewater raft run

## Pitch
**Hook:** back of a two-person inflatable raft, current already pulling. Paddle *alternating* L/R in
rhythm — clean alternate strokes build boost, and in the air the same rhythm **spins the raft for
trick points**. Plus the **GAUNTLET** (endless random river, gates refill the clock) and **TIME TRIAL**.
**Core loop:** 20 rivers (60-130 s) + endless Gauntlet. Thread slalom gates (+150, PERFECT +240, +3 s),
**thread the narrows** (+220), **hop the log-jam strainers** (+190), **spin free of eddies** (+160),
**send the drops** (+320), current boosts (+40), kickers through star tokens (+120 BIG AIR),
**spins FRONT/BACK/DOMBLE/TRIPLE (+160 x n²)**, crates, time gems (+5 s), slipstream lanes,
cross-currents, near-miss rocks (+25), log hops (+60 AIR), leaping salmon (-2 s), rockslide boulder
(+300), whirlpools / spike reefs / drifting logs / banks (3 hull hearts). x1->x5 chain. 1-3 stars,
best time + ghost per river; `#all` opens everything, `#tt` forces time trial.

## Structure
- games/rapids/index.html — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated ribbon(); water = custom ShaderMaterial (waves, analytic normals, thalweg depth
  ramp, fbm layers, bank foam, fake env reflection, sun path + glitter, fog, flow field) +
  instanced whitewater.
- Banks: 13-point profile x canyon factor, geometry AND vertex colours displaced by ONE function
  `dispY(ad,z,y)`, instanced cliff slabs / spires bedded into the solved face, boulder belt, merged
  plant instances, reeds, pebbles, 2 ridge layers. One sun vector `_sd` drives light+sky+glitter.
- Post: RenderPass -> UnrealBloom -> grade (S-curve, split tone, vignette, boost streaks, rim
  damage, grain) -> OutputPass.
- Score: addScore() x G.mult; bumpRun()/setMult(); hurt()/missGate() reset it.
- Music: musUpdate() 8th-note groove, tempo follows boost + gauntlet distance. M mutes (master bus).
- Occlusion fade: logs / drift logs / kickers / strainers / drops get cloned materials and fade
  over the 8 m behind hull.
- **Placement is a constraint solver**: every hazard re-rolls its z until clear of gates, narrows,
  other dams / eddies / drops, ramps and salmon, so two set pieces never fire two call-outs at once.
- window.DBG getters are test triggers (`l0..l19, gau, nw1, sa1, sl1, dm1, ed1, dp1, air, trick,
  win, kill, ...`); `window.RAP` exposes scene/`info`/`fps`; URL self-test `#all&t=l0@0,g1@2200[&fps]`.

## Rounds 1-18 (condensed)
1-4. Feel + art overhaul (stroke rhythm, water shader, sky, bloom+grade, themed HUD), then content:
  drift logs, kickers + star arcs, crates, whirlpool capsize, Gauntlet, gates refill the clock,
  x1->x5 multiplier, PERFECT gates, procedural music.
5-11. Teach pops, touch pads, slow-mo death cam, opaque kicker, rope-laced raft, damage flash, crew
  rebuild, TIME TRIAL ghost, slipstream lanes, cross-currents, time gems, spike reefs, rivers 12-14,
  thalweg pull, bedded boulders, stroke splash + FOV kick + hull squash, menu CTA.
12-14. Art pass (fake env reflection, ONE sun vector, designed canyon palette, fatter gates, HUD
  chip rework), then AIR TRICKS / THE NARROWS / SALMON / ROCKSLIDE / rivers 15-17, occlusion fade.
  **Bank geometry was never displaced** (only its colours) — `ribbon()` now takes `yoff`; one
  `dispY()` for geometry+colours+decor+slabs; call-out bands de-collided.
15-16. Live RIVER GOALS card, itemised win/lose panels, camera tracks the air, shadows (the shadow
  camera had no `updateProjectionMatrix()` so NOTHING had ever cast), key light 55-70 deg off axis,
  exposure/curve rebalance, the first 1.5 s dead time cut, steering 2x, one master mute bus.
17-18. Strainers (must HOP), eddies (spin free), drops (send it), rivers 18-20, Gauntlet
  graduation, generated 4th goal line, constraint-solver placement, cliff slabs buried so they stop
  floating in mid-air.

## Round 19 (this round) — the canyon finally reads as rock, and the screen stops whiting out
Shot 11 frames (menu, L1 start, strokes, strainer approach, eddy, drop, win, lose). The ten worst
things I could see, and what I did:
1. **THE GORGES WERE STILL SMOOTH DUNES.** Fourth round of the same complaint, so I stopped adding
   more bolted-on rocks and gave the wall EROSION instead: a `gully(z,ad)` term in `dispY()` carves
   two long-wavelength vertical channels down the face (up to 2 m, walls only — the shore band is
   untouched). Light now breaks into ribs and the face never reads as one continuous slope.
2. **There was no continuous geology at all** — only 2000 random wedges. Added **STRATA**: five
   shelf ribbons per side (top face + wet face + soffit) built through the same `dispY()` as the
   wall, so each ledge RUNS the length of the river and steps with the gullies. Welded to the face.
3. **A strata band rendered as a huge purple sheet across the river** on the sunset palette (new
   bug I introduced and found by bisecting with `RAP.scene()`). It was a backface-lighting artefact:
   `side:DoubleSide` + smooth normals on a loop cross-section. Now `FrontSide` + `flatShading`.
4. **THE WHITEWATER LAYER WAS DOUBLE-ROTATED.** `im.rotation.x=-PI/2` *and* every instance quaternion
   carried another `-PI/2`, so the foam layer was flipped face-down 0.19 m over an animated surface
   and read as detached white blobs hanging in the air. One rotation now, patches kept inside the
   channel, smaller and denser, opacity 0.24 -> 0.34 so they actually read as churning water.
5. **The drops whited out the entire frame** (storm river, four 4 m mist sprites at the lip plus two
   full-width additive sheets). Mist opacity 0.18 -> 0.085 and half size, and THE DROP was rebuilt:
   a dark dry cap, a near-black wet face hanging proud of it, a lit lip, a narrower curtain hugging
   the face, the boil piled at the FOOT and the mist under the lip. It now reads as a fall at 50 m.
6. **Four labels printed on top of each other** (drop + 3 stars + chain-up inside 0.3 s). `updateFloats`
   is now a real row layout: live floats are sorted by age and given their own 34 px row inside a
   296..484 px band, max three survive — a score ticker instead of a pile.
7. **The eddy was a white puddle on the beach** (radius to 4.9 m pushed to 0.46*HW, so the swirl +
   2.3*R foam rim spilled over the bank) and invisible from 50 m. Radius capped at 3.9, offset capped
   at 0.34*HW, plus an upstream TELEGRAPH: a pulsing ring and three flow arrows 16 m ahead of the
   pool, and a churn pile against the bank it pins you to.
8. **Camera roll went ~40 deg over on a bank scrape**, horizon out of frame exactly when you must
   read the river. Clamped to +/-9 deg.
9. **Slabs still protruded up to 3 m** after the gullies exposed them. Buried deeper (0.62*dp),
   spawn rate down a third, gully depth tuned so the ledges step rather than shatter.
10. Verified: menu, L1/L2 start + strokes, strainer approach, eddy, drop, win panel, lose panel,
    plain (no `#all`) load — **zero console errors, 60 fps** on every frame.

## Still weak (honest — round 20 starts here)
- **The strata shelves are one straight ruled surface per band.** They follow `dispY()` in y but not
  the wandering cliff line, so on a tight bend a band can sit 1-2 m off the face. Solving each band
  per-z (a custom geometry, not `ribbon()`) is the real fix.
- **The near shore is still a bare sand beach with grey lumps on it** for the first 100 m of every
  river — no scree, no fallen trunks, no wet-edge foam line. It is the first thing you see.
- **The strainer is still a dark band at speed.** It reads better now (taller crown, chevrons) but
  it needs the white water PILED UP against the upstream face, which is the last missing cue.
- **No new reward system this round.** Stars, best score and best time exist, but there is nothing to
  unlock: no raft skins, no medals beyond stars, no streak/leaderboard. This is now the weakest part
  of the loop and the obvious round-20 work.
- **Difficulty is still unverified by an actual player.** There is no autopilot, so nobody has run 20
  rivers end to end; the par times and the "60% of gates" goal are still a guess. Adding `DBG.auto`
  would make this testable in one command.
- Balance of the new drop/eddy tuning has only been checked visually from one camera position each.
- Water still has no whitewater around the spike reefs or the narrows gap, and no wave-crest
  follow on the flat shadow catcher (still one plane at y=0.18).
- Sky has no cloud shadow and no god rays; foliage is still blob lollipops; boulders are grey lumps.
- Gauntlet is still one long up-front build (~0.3 s hitch); no gamepad; ghosts have no wake.
- Drift logs still read as bars at distance and are the one object that can fully block the channel
  at low speed; dead code MAT.cliff / MAT.rampEdge / GEO.lantern.
