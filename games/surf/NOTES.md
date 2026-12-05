# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Ride the face (A/D carve, W pump, S stall/duck),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden shells,
skim hazards for CLOSE CALLS that fill a FEVER meter, ride SET WAVE windows for x2.
9 beaches + an endless Score Attack, 1-3 stars, boards + wetsuits unlock, localStorage saves.
`#all` unlocks everything. `#auto` autoplays beach 1 (scoring-balance test / attract mode).

## Rounds 1-5 (summary)
- **R1** killed the dead attract mode, rebuilt the chase rig, added sets & lulls, fixed the dead
  Space launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2** art direction: ripple normals, form shading, low side sun, procedural sand, softer swell.
- **R3** camera re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack; beaches 8-9.
- **R4** CLOSE CALLS + FEVER meter. Wave/curl rebuilt so the camera is never inside it. Shells
  rebuilt as scallops. HUD contrast. In-run difficulty ramp. Audio bed + event stings.
- **R5** palette + light rebuild, camera made rider-relative, crest made a solid white lip,
  bloom tamed, foam churn, offshore whitewater, saturated sky, sun raised, HUD overlap fixed.

## Round 6 (this round) — camera, wave read and first-10-seconds feel
### The 10 worst problems I saw in shot.mjs frames
1. **The camera looked DOWN on the wave.** Height was crest-relative
   (`py + 2.1 + (crestY-py)*0.30`, clamped to `crestY+3.4`), so the lens sat above the lip and
   the 8 m wall rendered as a flat diagonal sheet. There was no "dwarfed by a wave" feeling at all.
2. **The wave did not read as a wave.** The crest was off the top of the frame near the camera, so
   the only place you ever saw it was the horizon, as a thin white scratch. Up close it was a
   smooth teal→white gradient with no edge, no curl and no whitewater.
3. **The beach was invisible.** With the camera out in the channel and lower than the crest, the
   sightline over the lip hits the sand long before the shore — the tropical setting was a
   thumbnail on the horizon or nothing at all. The brief's whole art direction was missing.
4. **The whole frame was washed out.** Ocean fog was `near 300 / far 1500` tinted with the SKY
   colour, so everything past ~150 m turned pale cream. Sky horizon band was `uHor` cream up to
   h=0.26, i.e. the sky above the horizon was white — a white crest on a white sky.
5. **The water smeared.** All the mid-field noise (`streak`, `f1`, `f2`, `stri`) was low frequency
   in z, which stretches into long motion-blur ribbons running down the frame. No cross-line
   structure anywhere, so the mid-field had zero texture.
6. **The offshore whitewater lines read as floating garbage** — long white scratches on the
   left horizon that looked like debris/boats, not surf.
7. **The aerial had no height.** Launch vy 7.6, camera glued 1 m above the rider and looking
   exactly AT the rider, so a 5 m air looked like a 1 m hop and the rotation was unreadable.
8. **Objects flew through the camera.** The chase cam sits 7 m back; shells/rocks keep scrolling
   to z=-70, so a shell passed 2 m from the lens and its glow sprite filled a quarter of the
   screen with a yellow blob (seen in the wipeout frame).
9. **Rocks were sand-coloured** (0x9c8f78 + brown emissive) and sat on turquoise water as flat
   brown polygons — no telegraph, easy to miss, and they read as driftwood/scenery.
10. **Menu + results panel layout.** The "Kit" label collided with the last board chip; the
    results stats were a flex row that wrapped 7+1; a cleared beach had no confetti and the
    hazard-warning pill kept shouting over the win panel.

### What I changed
- **Camera rebuilt as a LOW BOARD CAM.** Every value is rider-relative
  (`ty = py + 1.9 + (crestY-py)*0.055`, `maxDrop 3.4`), dist 7.2, side 3.4, look 20 m ahead and
  3.6 m inboard of the rider, fov 72 (speed-pumped). The lens is now ~2.5 m under the crest, so
  the wall rises past the top of the frame and the beach sits over the lip. Aerial rig drops to
  the water and its look target sinks with height so the rider CLIMBS through the frame.
- **The swell peels in real sets.** `waveEnv` now ranges 0.26 → 1.12 (was 0.55 → 1.0) with a third
  harmonic. In a lull the wave drops to a third of its height and the whole beach opens up over
  the lip; in a set it swallows you. This is what finally puts the tropical setting in frame, and
  it makes the ride dynamic instead of one constant wall.
- **Sky + fog de-washed.** Horizon band cut to h<0.075 and `uTop` reached by h=0.26, so the sky is
  saturated blue right down to the horizon. Ocean fog pushed to 420/2400 and tinted from the WATER
  colour at 0.82 brightness.
- **Water re-textured.** New `cross`/`cross2` high-frequency chop running ACROSS the line (the
  missing speed cue), `f1/f2/stri` z-frequencies raised 3-5x, `footDark` trough term, a hard
  `lipShadow` dark line immediately under the white lip, a noise-proof `lipEdge`, and `shed` —
  whitewater streaming back down the face from the crest. Foam is now a high-contrast ramp
  (deep blue-green hollows → bright crest) that is itself shaded by the sun.
- **Offshore whitewater tamed**: fewer, shorter, further out; no more horizon garbage.
- **Crest spray quadrupled** and thrown higher — it is the only part of the lip that is reliably
  in frame, so it has to carry the read.
- **Aerials are bigger**: launch vy 9.4 + spd*0.26 + fp term (≈1.8 s of air), camera rig drops and
  looks up, fov 76.
- **Near-lens cull**: any pooled object with `z < -4.5` is hidden, so nothing flies through the
  camera any more.
- **Rocks** are wet slate (0x4d5a66) with a brighter, bigger warning halo.
- **Night level** got a `uFoamGlow` uniform (0.45) so the whitewater does not blow out to a white
  sheet under a dim moon — Moonlight Reef now reads as glowing water instead of fog.
- **HUD/menu**: banner moved to 27% (was overlapping the goal panel), gear row is a 2-column grid
  (Board / Kit no longer collide), results stats are a 4-up grid of chips, stars pop in one by one,
  a 150-piece confetti burst fires in front of the lens on a cleared beach, and the warn pill /
  hint / trick readout are cleared when the run ends.

### Verified with shot.mjs
Menu, beach 1 start + 20 s of play, carve up/down, aerial with spin + grab, wipeout on a rock,
forced win panel, Moonlight Reef (night), Barrel Bay, Score Attack. **Zero console errors** on
every run. Autoplay beach 1 finishes ~9.5k against a 6.5k target with 0 tricks, so the goals are
reachable but still ask for skill.

### Still weak — start the next round here (be honest)
- **The crest still has no hard silhouette near the camera.** The lip edge and dark shadow line
  help, but from the normal riding line the crest is right at the top edge of the frame, so the
  single strongest "this is a wave" cue is only visible in lulls. A short forced "look back at the
  wall" beat on a big set, or a lip that throws visibly INTO frame, would fix it.
- **The tube moment is still carried by vignette + slow-mo**, not geometry. There is no curtain of
  water over the rider.
- **Speed feel is still weak.** No speed lines, no motion blur, no camera punch on pump; the wake
  trail is a faint white smear. A first 10 s should feel faster than it does.
- **The rider is still a doll**: bolt upright, arms straight out, no crouch depth tied to carve,
  no board angle at speed, no squash-and-stretch on landing.
- **No feedback for how close a close call was**, and fever balance is still untuned by a human.
- **Trick system is shallow**: spins/flips only, no two-air combo chain, no reason to prefer a hard
  trick over a safe 180. Landing tolerance is guesswork — there is no visual "you will land it"
  cue other than the HUD turning green.
- **Beach 1's first 10 seconds are empty**: no hazard, no shell run and no barrel until ~15 s in.
  The opening should teach carve → pump → first shell in the first five seconds.
- **The menu background is half dead open water**; the attract cam should orbit the rider.
- **Score targets are still derived from one autoplay run**, not from a bot that tricks and tubes.
