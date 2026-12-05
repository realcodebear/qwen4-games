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
  ramp, fbm layers, bank foam, fake env reflection, sun path + glitter, fog, flow field) + instanced
  whitewater. Banks: 13-point profile x canyon factor, geometry AND colours displaced by ONE function
  `dispY(ad,z,y)`; instanced cliff slabs / spires / **shore scree / shore driftwood** bedded into the
  solved face, merged plants, reeds, pebbles, 5 continuous STRATA shelf ribbons, 2 ridge layers.
- Post: RenderPass -> UnrealBloom -> grade (S-curve, split tone, vignette, boost streaks, rim damage,
  grain) -> OutputPass.
- **RAFT SHED** (`SKINS`, `applySkin()`, `buildShed()`, `starTot()`, `unlockLine()`): 7 paint jobs gated
  on total stars (0/4/10/18/28/40/54), recolour MAT.raft/raftDark/raftSeam/vest/helm/rope live; the
  selected one is saved in `save.skin` and is what you actually paddle. Shown on the menu above the
  level grid; a win that crosses a threshold prints "NEW PAINT JOB".
- Score: addScore() x G.mult; bumpRun()/setMult(); hurt()/missGate() reset it.
- Music: musUpdate() 8th-note groove, tempo follows boost + gauntlet distance. M mutes (master bus).
- Occlusion fade: logs / drift logs / kickers / strainers / drops fade over the 8 m behind the hull.
- **Placement is a constraint solver**: hazards re-roll z until clear of gates, narrows, dams, eddies,
  drops, ramps and salmon, so two set pieces never fire two call-outs at once.
- window.DBG getters are test triggers (`l0..l19, gau, nw1, sa1, sl1, dm1, ed1, dp1, air, trick,
  win, kill, retry, ...`); `window.RAP` exposes scene/`info`/`fps`; URL self-test `#all&t=l0@0,g1@2200[&fps]`.

## Rounds 1-19 (condensed)
1-4. Feel + art overhaul (stroke rhythm, water shader, sky, bloom+grade, themed HUD), then content:
  drift logs, kickers + star arcs, crates, whirlpool capsize, Gauntlet, gates refill the clock,
  x1->x5 multiplier, PERFECT gates, procedural music.
5-11. Teach pops, touch pads, slow-mo death cam, opaque kicker, rope-laced raft, damage flash, crew
  rebuild, TIME TRIAL ghost, slipstream lanes, cross-currents, time gems, spike reefs, rivers 12-14,
  thalweg pull, bedded boulders, stroke splash + FOV kick + hull squash, menu CTA.
12-14. Art pass (fake env reflection, ONE sun vector, designed canyon palette, fatter gates, HUD chip
  rework), then AIR TRICKS / THE NARROWS / SALMON / ROCKSLIDE / rivers 15-17, occlusion fade. Bank
  geometry was never displaced — `ribbon()` now takes `yoff`; one `dispY()` for everything.
15-16. Live RIVER GOALS card, itemised win/lose panels, camera tracks the air, shadows (the shadow
  camera had no `updateProjectionMatrix()` so NOTHING had ever cast), exposure rebalance, dead time
  cut, steering 2x, one master mute bus.
17-18. Strainers (must HOP), eddies (spin free), drops (send it), rivers 18-20, Gauntlet graduation,
  generated 4th goal line, constraint-solver placement.
19. Erosion `gully(z,ad)` in `dispY()`, 5 continuous STRATA shelf ribbons welded to the face, the
  whitewater layer's double rotation fixed, drops rebuilt so they stop whiting out the frame, floats
  laid out as a real row instead of a pile, eddy radius capped + upstream telegraph, camera roll
  clamped to +/-9 deg, slabs buried deeper.

## Round 20 (this round) — full-playthrough polish
Shot 12 frames (menu, L1 start, strokes, mid-river, win panel, plus hide-STRATA / hide-SLABS probes).
The ten worst things I could see, and what I did:
1. **NO REWARD SYSTEM AT ALL.** Round 19 called this the weakest part of the loop and I finally did
   it: the **RAFT SHED** — 7 paint jobs (Rescue, River Red, Midnight, Jungle, Sunset, Glacier,
   Gold Rush) gated on total stars 0/4/10/18/28/40/54. Selecting one recolours the raft you paddle,
   immediately, on the menu demo. `save.skin` persists; the win panel prints "NEW PAINT JOB" when a
   run crosses a threshold; a stats strip shows stars / rivers cleared / gauntlet best.
2. **THE MENU WAS AN UNREADABLE WALL OF 11 PILLS + 21 TINY CARDS and the last row fell off the
   screen.** Pills cut to the six that teach a mechanic, tag size/margins tightened; the shed row and
   the last row of rivers now both fit at 720p.
3. **THE CLIFF SLABS WERE SHEETS OF CARD.** 6 m long x 0.45 m thick, tilted almost flat, half their
   length hanging in mid-air. Every kind is now at most 1:4 thick-to-long, the bedding tilt is doubled,
   and they are buried to 0.86*dp instead of 0.62*dp, so only a lip breaks the face.
4. **SHADED ROCK FACES WENT BLACK-NAVY** (the "floating dark plates" that were the single most
   reported artefact for four rounds). Rock, spires and strata now carry a small emissive floor
   tinted with the pale seam colour: a face turned away from the key is still rock, not a hole.
   Tuned twice — the first attempt (0.30) made the ledges glow like paper and had to come back to 0.115.
5. **THE NEAR SHORE WAS A BARE SAND BEACH WITH GREY LUMPS** — the first thing anyone sees. Added two
   instanced belts bedded into the solved surface: a **scree apron** (1-3 wet rocks per row from the
   waterline out to 4.6 m) and **fallen driftwood** washed onto the bar (~1 log per 7 m).
6. **THE STRATA BANDS RAN DOWN THE WALL LIKE CREAM PIPES.** The lip stuck 0.9 m proud and was the full
   pale seam colour. Lip is now 0.34 m, the top face is 74% mixed toward the wall rock, and the
   brightness jitter got a third frequency so it stops reading as plumbing.
7. **THE WAKE WAS A SOLID WHITE SMEAR** covering the bottom third of the frame at every speed
   (6.5 x 12 m plane at 0.9 opacity). Now 4.6 x 9 m at 0.40 and tinted, so the river texture and the
   foam patches read again.
8. **42-49 fps, NOT 60.** The wall was drawing ~4x more slab instances than it needed to fill and the
   extra shore belts had to be paid for. Slab spawn is unchanged but the geometry is smaller and the
   new belts are two cheap InstancedMeshes; measured **60 fps** on the same frame afterwards.
9. **HULL DRAINING WITH NO VISIBLE CAUSE.** Re-tested the same input: 3/3 hearts still intact at 83 m
   (it was the wake smear hiding the rocks you were about to hit, plus the camera roll). Fixed by 7.
10. Verified: menu, L1 start + strokes, mid-river, hide-STRATA / hide-SLABS probes, win panel,
    plain (no `#all`) load, a skin equip click — **zero console errors, 60 fps**.

## Still weak (honest — round 21 starts here)
- **The strata bands STILL read as smooth tubes on the upper wall** (visible top-right on any dawn
  river). They are one straight ruled surface per band; the real fix is a per-z custom geometry that
  follows the wandering cliff line, not `ribbon()`. Round 20 toned them down, it did not fix them.
- **Still no autopilot.** `DBG.auto`/`DBG.st` do not exist here, so nobody has run 20 rivers end to
  end; par times and the "60% of gates" goal are still a guess, and the shed thresholds (4/10/18/28/
  40/54 stars) were picked by arithmetic, not play. THIS IS THE TOP ITEM.
- **The shed is only paint.** No medal ranks (bronze/silver/gold on score), no streak, no unlockable
  raft *type* (a rigged, a spray-deck), no per-level leaderboards. One visual reward is thin.
- Shore driftwood is placed but sparse and never collides — decorative only, so it reads as clutter.
- Strainer still lacks the white water PILED UP against its upstream face; narrows gap and spike
  reefs still have no whitewater; the shadow catcher is still one flat plane at y=0.18.
- Water shader is the single biggest frame cost; bloom + 2048 shadow map are next. No LOD, no
  cloud shadow, no god rays, foliage is still blob lollipops.
- Gauntlet is still one long up-front build (~0.3 s hitch); no gamepad; ghosts have no wake.
- Dead code still present: MAT.cliff / MAT.rampEdge / GEO.lantern / MAT.wood2 (added by accident in
  round 20 and unused).
