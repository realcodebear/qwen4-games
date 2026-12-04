# golf — NOTES

## Iteration 7 (R03 — NEW CONTENT: five new mechanics + four new holes + level select)

Focus this round: **real content**, and everything old keeps working.

### The 10 worst problems found by playing (~25 screenshots, all 9 holes)
1. **There was no level select at all.** CLAUDE.md asks for one; the menu had a single
   "TEE OFF" button, no way to jump to a hole, no visible progress, nothing to unlock.
2. **Only 5 holes, all built from 3 ideas** (ramp / windmill / bumper+mover). The second
   half of the round was the same shot with different props. No new mechanic existed.
3. **Nothing new to learn after hole 3** — no fail variety, no surface that changed the
   physics, no hazard other than "fall off".
4. **Per-hole scores were never saved.** Only the whole-round best. A player who replayed
   one hole got nothing back.
5. **Finishing a hole played on its own dumped you on a 9-row scorecard full of dashes**
   and a "PAR 30 (-29) NEW RECORD!" headline for a single putt.
6. **The first version of the gravity well drew a 4.8 m wireframe sphere** over the fairway:
   a giant white debug dome covering the whole scene and the Earth.
7. **The bounce pads fired at the outer rim of the dish**, launching the ball a metre early,
   so every tuned arc fell short and hole 8 was unbeatable.
8. **The pads also snapped nothing and kept the incoming speed**, so the same putt could
   overshoot the mid island or die on it — an untestable, unlearnable mechanic.
9. **A far wall on the mid island clipped the launched ball** on the way out (0.15 m of
   clearance) and killed the chain even when the arc was right.
10. **The menu copy was hard-coded**: "FIVE HOLES", "PAR 15", "/15" stars — all wrong the
    moment a hole was added.

### What changed
- **FIVE new mechanics, all in `stepBall`/`collideBox` so the shot preview simulates them
  for free** (the player sees the ball die on ice, get swallowed by a well, or chain a pad
  before committing):
  - **Frost patch** — a slick plate of frozen regolith, 0.11x drag. Putts run away.
  - **Bounce pad** — a trampoline dish. With a `launch` vector it is a *tuned catapult*:
    it snaps the ball to the dish centre and fires a fixed arc, so the chain always lands.
  - **Gravity well** — a tethered singularity that bends every arc (inverse-falloff pull,
    solid core that flings you back). Pull radius is drawn as a **ground field decal**.
  - **Sweeper arm** — a bar rotating about a vertical hub. New collider kind `rblade`:
    contact velocity is `omega x r`, so the ball gets genuinely flicked sideways.
  - **Wormhole pair** — linked rings; roll in, leave the twin with your speed intact.
- **FOUR new holes** (now 9, par 30): **6 FROST RUN** (ice + sweeper + bunkers),
  **7 SINGULARITY** (a divider splitting two channels under a well that drags you back to
  the middle), **8 CHAIN REACTION** (two bounce pads across two voids — verified hole-in-one
  in one putt), **9 WORMHOLE NINE** (linked rings skipping a 3.4 m void).
- **Level select** (`SELECT HOLE` on the menu, `#levels` for screenshots): a 3x3 grid of
  cards with par, best-ever strokes, best rating stars, completed/locked state, a
  COMPLETED x/9 and RATING x/27 footer. Holes unlock as you finish them; `#all` unlocks all.
- **Per-hole persistence**: `moongolf-prog` stores best strokes + best stars per hole and
  how far you got. The menu chip now shows best round *and* total stars.
- **A solo-hole result card**: a hole played from the level select gets its own
  "HOLE COMPLETE / BEST EVER" panel with PLAY IT AGAIN + SELECT HOLE, instead of a
  nine-row scorecard of dashes.
- **All copy is derived from `HOLES`** now (hole count, total par, star denominator).

Verified by playing: menu → level select → each of the 9 holes entered directly → a putt on
1, 6, 7, 8 and 9 → the portal chain, the pad chain, the well bend and the ice run all fire →
fall-into-space fail → hole-in-one card → scorecard. Zero console errors, 60 fps.

### Still weak (honest — the next round starts here)
1. **No second MODE.** Everything is stroke play. A time attack, a "collect the three
   moon rocks per hole" objective, or a daily seeded hole would add real replay value.
2. **The regolith still tiles visibly** at low camera angles (one 512 px crater texture,
   repeat 9) and is still more purple than the "grey moon" of the brief.
3. **The boulders still read as white plastic umbrellas** — faceted icosahedron clusters,
   too bright and too round. They are the worst-looking thing on the horizon.
4. **The Earth is still ~60 px** and lands behind the HUD panel on holes 1 and 7.
5. **Holes 6-9 are geometrically plain**: long rectangles. Holes 2-5 at least have islands
   and ramps; the new ones are "a lane with stuff in it".
6. **No unlockables beyond holes.** No ball skins, no clubs, no trail colours.
7. **The sweeper arm is under-tuned** — at 1.15 rad/s it rarely hits a slow ball; the
   timing puzzle is soft.
8. **Adaptive quality still missing**: 2048 shadows + bloom + a 460-step preview per frame.
9. **No music**, just a pad and SFX.
10. **Difficulty is still untested by a real player** — pars for 6-9 are guesses.

---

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
