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
best time + ghost per river, **7 raft paint jobs unlocked by stars**, `#all` opens everything, `#tt` TT.

## Structure
- games/rapids/index.html — one file, three r187 import map, postprocessing addons, no other libs.
- River = generated ribbon(); water = custom ShaderMaterial (waves, analytic normals, thalweg depth
  ramp, fbm layers, bank foam, fake env reflection, sun path + glitter, fog, flow field) + TWO
  world-anchored whitewater InstancedMesh layers (big churn patches every 1.6 m + additive speckle
  every 1.15 m). Banks: 13-point profile x canyon factor, geometry AND colours displaced by ONE
  function `dispY(ad,z,y)`; instanced cliff slabs / spires / shore scree / driftwood, merged plants,
  reeds, pebbles, 5 jittered STRATA shelf ribbons, 2 ridge layers.
- Post: RenderPass -> UnrealBloom (HALF resolution) -> grade (S-curve, split tone, vignette, boost
  streaks, rim damage, grain) -> OutputPass.
- **RAFT SHED** (`SKINS`, `applySkin()`, `buildShed()`, `starTot()`): 7 paint jobs gated on total
  stars (0/4/10/18/28/40/54), recolouring MAT live; saved in `save.skin`; shown on the menu.
- Score: addScore() x G.mult; bumpRun()/setMult(); hurt()/missGate() reset it.
- Music: musUpdate() 8th-note groove, tempo follows boost + gauntlet distance. M mutes.
- **Placement is a constraint solver**: hazards re-roll z until clear of gates, narrows, dams, eddies,
  drops, ramps and salmon, so two set pieces never fire two call-outs at once.
- window.DBG getters are test triggers (`l0..l19, gau, nw1, sa1, sl1, dm1, ed1, dp1, air, trick,
  win, kill, retry, ...`); `window.RAP` exposes scene/`info`/`fps`; URL self-test `#all&t=l0@0,g1@2200[&fps]`.

## Rounds 1-20 (condensed)
1-4. Feel + art overhaul (stroke rhythm, water shader, sky, bloom+grade, themed HUD), then content:
  drift logs, kickers + star arcs, crates, whirlpool capsize, Gauntlet, gates refill the clock,
  x1->x5 multiplier, PERFECT gates, procedural music.
5-11. Teach pops, touch pads, slow-mo death cam, opaque kicker, rope-laced raft, damage flash, crew
  rebuild, TIME TRIAL ghost, slipstream lanes, cross-currents, time gems, spike reefs, rivers 12-14,
  thalweg pull, bedded boulders, stroke splash + FOV kick + hull squash, menu CTA.
12-14. Art pass (fake env reflection, ONE sun vector, designed canyon palette, fatter gates, HUD chip
  rework), then AIR TRICKS / THE NARROWS / SALMON / ROCKSLIDE / rivers 15-17, occlusion fade.
15-16. Live RIVER GOALS card, itemised win/lose panels, camera tracks the air, shadows fixed (the
  shadow camera had no `updateProjectionMatrix()`), exposure rebalance, dead time cut, steering 2x.
17-18. Strainers (must HOP), eddies (spin free), drops (send it), rivers 18-20, Gauntlet graduation,
  generated 4th goal line, constraint-solver placement.
19. Erosion `gully(z,ad)` in `dispY()`, 5 continuous STRATA shelf ribbons, whitewater double rotation
  fixed, drops rebuilt, camera roll clamped, slabs buried deeper.
20. RAFT SHED (7 paint jobs, the first real reward system), menu reworked to fit 720p, cliff slabs
  thickened and buried, emissive floor on rock so shaded faces stop going black-navy, shore scree +
  driftwood belts, strata toned down, wake smear shrunk, 60 fps restored.

## Round 21 (this round) — feel, water and the walls
Shot 20 frames: menu, plain load, first 10 s of play, A/D rhythm, air, mid-river, a storm late
river, gate pass, win panel, lose panel, restart. 20 PNGs reviewed like a harsh reviewer.

**The ten worst things I could see, and what I did:**
1. **THE RIVER WAS A SMOOTH BLUE SWIMMING POOL.** The single biggest failure of a game called
   RAPIDS. One foam patch every 3 m, 42% thrown away, another 46% killed by the "rapids section"
   test, at 0.34 opacity — roughly one fleck every 12 m, invisible. Rebuilt as TWO dense
   world-anchored instanced layers (churn patches every 1.6 m + additive speckle every 1.15 m),
   the shader's section gate raised to a 0.34 floor so whitewater exists everywhere with calm
   gaps, and the opacity up. The channel now visibly churns past the raft at every distance.
2. **THE FIRST TEN SECONDS WERE INERT.** The raft entered at 70% of the current, boost 0, over an
   empty smooth river. It now enters at full speed with boost already in the tube — and because of
   1 there is whitewater the instant the run starts.
3. **THE GORGE WALLS RENDERED AS ONE SMOOTH CREAM PLASTIC SHEET.** The rock palette was near-white,
   the pale seam was 42% of it and the crevice term was weak, so any wall without slabs was a blank
   beige ramp. Wall rock is ~25% darker and cooler, the seam is 20%, crevices doubled, plus a
   high-frequency grain on the WALL ONLY, and the shore sand/gravel desaturated to match (the old
   near-white sand against dark rock read as neon yellow).
4. **THE STRATA BANDS READ AS PLASTIC PIPES — for the third round running.** Rounds 19 and 20 both
   recoloured them and both failed, because the problem was SHAPE: a band is one straight ruled
   surface, so its lip is a perfect smooth curve. Every vertex is now jittered by two octaves of
   the canyon noise in Y and X and the normals recomputed, so the ledge wanders and the highlight
   breaks into facets. The pale emissive floor is gone (it was tinted the seam colour, so the bands
   glowed from inside).
5. **EVERY RIDGE TREE WAS A BLACK SMOUDGE.** The key is a 3/4 side light, so the far bank is always
   turned away and flat-shaded foliage went to near zero. Foliage now carries a dim green emissive
   floor (the same trick the rock uses) and the conifer is lighter.
6. **A / D ON THE MENU DID NOTHING.** The title screen says "ALTERNATE A / D FOR SPEED" and the very
   first input a new player tries was dead. `paddleKey()` now launches the run from the menu (and
   from a win/lose panel) and takes the first stroke; the CTA line advertises it.
7. **THE MENU BACKDROP WAS A BRIGHT BLURRED YELLOW SMEAR.** The demo lens sat 15 m back at 7.4 m
   looking 30 m ahead, so the strips either side of the title card were nothing but near bank. The
   demo camera is now 17.5 m back at 9 m looking 44 m downstream, and the scrim is a proper vignette
   with a slight brightness cut, so the world behind reads as an intentional dark canyon.
8. **FRAME COST.** Measured 28-42 fps in play while adding the whitewater. Bloom now runs at HALF
   resolution (visually identical for a soft glow, and the resize handler keeps it there); the two
   foam layers were tuned for density-vs-overdraw. Back to a steady 60 fps on river 1 and 48 on the
   storm river 20 with rain.
9. **THE HINT LINE LIED.** It listed SPACE but not the paddle keys that now also start a run.
10. Verified: plain load, `#all` menu, first 10 s, A/D rhythm, gate pass + PERFECT, mid-river,
    river 20 (storm, drops, rain), win panel, lose panel, R restart, A/D-from-menu — **zero console
    errors** on every one.

## Still weak (honest — round 22 starts here)
- **The upper bank face is STILL a smooth sheet** on sunlit rivers (bright golden on river 1 left,
  orange on river 20 right). The slabs only bed into the lower wall, so above ~8 m the face is bare
  `ribbon()`. The real fix is the one round 19 already named: a per-z custom geometry that follows
  the wandering cliff line, or extending slab coverage up the whole profile.
- **The new whitewater is uniform.** Real rapids have structure — piles against rocks, a boil below
  each kicker, calm water in the eddies. Right now the same density covers every metre of channel.
  Tying patch density to the rock/log/kicker placement would sell it and cut overdraw at the same time.
- **Still no autopilot.** Nobody has run 20 rivers end to end; par times, the "60% of gates" goal and
  the shed thresholds are still arithmetic, not play. TOP ITEM, unchanged for three rounds.
- **The shed is only paint.** No medal ranks, no streak, no unlockable raft *type*, no leaderboards.
- The big "SLIPSTREAM" call-out fires on river 1 although slipstream lanes are sold as a river-12
  mechanic (lanes are generated on every river). Either hide lanes early or stop teaching them late.
- Gate banners still clip the lens for a frame as you pass, and the big "GATE +3s" pop sits on top
  of the banner text.
- Strainer still lacks whitewater piled against its upstream face; narrows and spike reefs have none;
  the shadow catcher is still one flat plane at y=0.18.
- Water shader is the biggest frame cost; no LOD, no cloud shadow, no god rays, foliage is still blob
  lollipops. Gauntlet is one long up-front build (~0.3 s hitch); no gamepad; ghosts have no wake.
- Dead code: MAT.cliff / MAT.rampEdge / GEO.lantern / MAT.wood2 (added by accident in round 20).
