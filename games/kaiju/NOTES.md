# Kaiju! Toy City Rampage — marathon 21

## Pitch
40 m toy-scale monster in a sunny / dusk / night tilt-shift toy metropolis. WASD lumber, **SHIFT** RUSH,
SPACE leap (hold = higher), SPACE again = SLAM, hold **F** = ATOMIC BREATH, **Q** = ROAR. Flatten X% of the
city before the clock dies **and clear the level's BONUS GOALS**. 11 levels, 3 skies, 4 skins, stars +
best scores in localStorage, `#all` unlocks everything.

## Rounds 1-5 (kept, summarised)
- **R1** camera crane/orbit solver, camera-relative WASD, variable jump, slam dive, monster rig, trample +
  wobble/topple/rubble, leading enemy shots + global fire gate, HUD chips + minimap + threat arrows, pause.
- **R2** art direction: per-instance facade UV patch, podiums, roof caps, AC units, contact-shadow decals,
  camera safety net + menu hero camera, sky shader, asphalt + crosswalks, procedural hide, desaturated debris.
- **R3** ATOMIC BREATH (charge meter, beam cam), ROAR, artillery silos with ballistic shells, MECHA-GORILLA
  boss, 3 new levels + night sky, camera-in-wall fix, persistent rubble, compact level select.
- **R4** BONUS GOAL system, TRAMPLE RUSH dash, UnrealBloom, emissive night windows + street lamps, killable
  gunships, adaptive score + ambience + heartbeat, levels 10 and 11, slow-mo, level-select grid.
- **R5** camera rewritten as a line-of-sight solver, beam cam "broadside" (still broken), HUD consolidated
  into one vitals card, local tactical minimap, popups clamped, stars + end panels rebuilt, level select
  re-typeset, SOUND/BLOOM/SHAKE settings, menu hero weighting, destructible park trees, difficulty retune.

## Round 6 (this round) — camera, beam, game feel
Reviewed with ~12 shot.mjs passes: start, level select, L1 start + walk + turn, leap, slam, breath,
roar, win, lose, pause, L9 mech level, L11 night, DBG.cam()/probe() telemetry.

### The 10 worst things found
1. **The camera craned to a bird's-eye view in every dense level.** The solver demanded all three sight
   lines (head/chest/feet) be clear and fell back to lift 38-54 m. In L9/L10/L7 that fallback fired almost
   constantly, so the boss level played like a top-down puzzle and a roof wedge filled the bottom of frame.
2. **The beam camera was still behind the monster.** During breath `baseA` was set to `P.yaw` (in FRONT)
   while `BOFF` offsets were all positive and got added to `BREATH.side=+1.42`, so the best-scoring angle
   came back at ~150° off — i.e. behind. The beam was foreshortened into a small white puff behind the head.
3. **The beam was a screen-filling white wedge.** r=2.6/3.9 with additive glow + bloom covered half the
   frame and hid the city.
4. **ATOMIC CHARGE read 20% at t=0** on every level (`BREATH.charge=Math.max(charge,20)` in startLevel),
   which looks like a save/bug artefact.
5. **Dust was opaque white popcorn.** `smoothstep(0.5,0.1)` sprites at alpha 0.85, size 3-7 growing x2.5,
   46 per slam — a solid white blob that hid the kaiju's legs and the street.
6. **Collapsed blocks left five lonely grey boulders.** No footprint, so a flattened city block still read
   as an empty lot with litter; flying debris were bright 1.5 m grey cubes hanging in the air.
7. **The tail was four separate green cylinders** with rotation gaps at each joint — it read as a stack of
   floating tubes / a detached arm. The spine plates were buried inside the torso and invisible.
8. **No arrow to the objective.** The mech and the silos spawned off-screen with no pointer; the boss bar
   sat empty while you had no idea which way to walk.
9. **The camera could end up inside the mech**, filling a third of the frame with an unreadable black blob
   (mech materials were near-black in the dusk sky).
10. **Money popups stacked and landed on the HUD** (`+$207`/`+$257` on top of each other and on the
    minimap), and the `ATOMIC BREATH!` banner overlapped the boss bar.

### What changed
- **Camera solver re-graded (1).** Sight lines are now weighted, not counted: head `2.0`, chest `0.55`,
  feet `0.22`, times 2600. A shot with the head clear always beats one with the head blocked, and the
  "still walled in" fallback pulls the camera IN (0.58/0.44/0.34 × wantD) with only 3-26 m of lift instead
  of 38-54. Base rig lowered and widened: `CAMH 15.5→12.5`, `CAMD 33→35`. CamY on L9 went 49 → 23.
- **Beam cam fixed for real (2).** During breath `baseA = P.yaw + π` (behind) and the solver's preference
  anchor is now `baseA + BREATH.side` instead of the running orbit, so it holds a broadside 3/4 shot;
  `BOFF` widened to ±1.1. Verified with `DBG.cam()`: the kaiju is in profile with the beam crossing frame.
- **Beam re-shaped (3).** Core radius 2.6→1.5·0.42, glow 3.9→2.15 at 0.20 opacity, and the muzzle flash +
  tip flare now sit at the *impact* distance rather than at the far end of a 130 m barrel; the light rides
  the middle of the visible span. Breath camera distance 50→74 so the lance never crosses the lens.
- **Charge starts at 0 (4)** and is earned from wrecks as before.
- **Particles rebuilt (5).** Soft `(1-d²)²` falloff instead of a hard smoothstep, per-particle value
  jitter, alpha `t²·fade·ka` with `ka=0.5` for dust (sparks keep 1.0), smaller (2.4-5.4) slower puffs, and
  every dust call re-tinted from ~0.80 white to 0.55-0.66 so plumes have depth.
- **Destruction footprint (6).** `addRubble()` now lays a flat tinted site slab plus an 8-chunk mound over
  the whole footprint (`RUB_N 220→460`), debris are smaller, darker, fall faster (g 30→46) and settle.
- **Kaiju silhouette (7).** Tail segments overlap by 45%, each joint gets a sphere, and the tip is a cone —
  one continuous limb. The spine ridge is 8 larger plates placed ON the back surface, neck→tail (the old 6
  were buried inside the torso box and invisible from every angle).
- **Objective arrows (8).** `updateArrows()` now takes `[x,z,colour,label]` and adds the MECH (gold) and the
  nearest live SILO (cyan) with a text tag, so an off-screen boss is always findable.
- **Mech (9).** Added to the camera obstacle list as a synthetic box (`mechBox`), and its hull/trim/dark
  materials lightened + given emissive so it reads against dusk instead of being a silhouette.
- **Popups + banner (10).** Slots rotate through 5 offsets, clamp rect tightened to avoid the top chips,
  the vitals card and the minimap; `#msg` moved from 26% to 33% so it clears the boss bar.
- **Menu hero shot** now grades the REAL camera→monster segment with `segClear` plus a "parked against a
  facade" penalty, from a higher, wider orbit (R 44→60, H 27→58) — the start screen no longer has a grey
  wall across the right half.

Verified: fresh flow start → select → play → pause → win/lose → restart, L1/L5/L9/L10/L11 all load,
**zero console errors**, 60 fps on the heaviest levels.

## Still weak (round 7 starts here)
- **The menu hero camera is better but not good**: at R60/H58 the monster is small and a near roof still
  clips the bottom of the frame on some orbits. It needs a real "frame the hero" solve, not a scan.
- **The tail taper is still visible as rings** from directly behind, and the arms read as tubes from the
  rear 3/4 view. A skinned/lathed tail or a tapered extrude would fix it properly.
- **No pedestrians**; cars still respawn instantly. The streets feel empty between wrecks.
- **Goals are static** — no procedural goal, no goal-rush timer, no combo linking goals together.
- **The mech is still one-note**: straight-line AI, one stomp, no second phase or weak point, and its
  `hp=1600` makes it a damage sponge rather than a duel.
- **Night levels are still dark in the streets** despite the R5 hemisphere bump; the lit windows do most
  of the work.
- **Audio is functional but flat**: no music variation per sky, no distinct silo/heli motifs.
- **Score inflation continues**: chain multipliers still make five buildings worth ~$1200.
- **No difficulty selection / assist, no touch or gamepad support.**
- **The "previous best" line on the win panel shows the NEW best** (it is written before the compare) —
  cosmetic but it looks broken.
