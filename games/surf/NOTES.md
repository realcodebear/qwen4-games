# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Ride the face (A/D carve up & down, W pump,
S stall/duck), launch off the lip with Space for spins/flips/grabs, duck into barrels for
big points, collect golden shells for combo. 7 beaches, 1-3 stars, boards + wetsuits unlock.
`#all` in the URL unlocks everything. Wave height varies down the line (sets & lulls).

## Round 1 — bugs, camera, game feel
Fixed the fatal `G.auto` attract-mode bug (keys did nothing), rebuilt the chase rig
(down-the-line, swings outboard into carves), gave the wave a real lip + sets and lulls,
re-based scoring so the targets are reachable, fixed the dead Space launch, spins count in
180s with a live degree counter, level 1 got hazards, shells are readable and magnetised,
bigger wipeout, HUD reworked (board pips, ride timer, target, face-height gauge).

## Round 2 (this round) — art direction: lighting, water, materials, HUD
### The 10 worst problems, seen in shot.mjs frames
1. **The wave face was a featureless flat cyan wall** filling the right half of every frame —
   no ripples, no form, no glitter. It read as a plastic sheet / fog.
2. **Everything was washed-out grey-blue.** "Sunny tropical" looked like an overcast morning:
   fog started at 340 m, the sky never reached full blue, clouds were grey blobs.
3. **The rider was a silhouette.** The sun sat in front of the camera, so the surfer's back
   (the only side we ever see) was unlit — a red slab with a black dot for a head.
4. **The lip was a milky veil**, not a curl: a 1 m translucent sheet smeared across the frame.
5. **The beach was a flat tan plane** with sparse props — no grain, no wet/dry separation.
6. **The far-field water was covered in white "scratch" streaks** (two hard sine lines) that
   read as rendering artefacts, not swell.
7. **Composition:** the rider was ~55 px tall in a frame that was 45% empty sky; fov 60-69.
8. **Menu was an opaque cream slab** over a navy void — you never saw the world you were about to surf.
9. **Trick HUD lied**: on the ground it showed a green "0° RELEASE - LAND IT" (0 is a multiple of 180).
10. **Nothing popped**: bloom 0.26/0.9, exposure 0.98, grade saturation 1.14 — flat and timid.

### What I changed
- **Water shader re-lit and re-textured** (the big one):
  added a `rip()` ripple height field sampled 3x to perturb the normal, so every square metre of
  the face has moving chop and real specular; deepened the colour ramp (pale surf at the sand →
  jade face → deep blue channel), added form shading (dark trough, lit wall), a cast shadow the
  crest throws onto the face below it, thin-water glow under the lip, long striations of thick
  water running down the wall, fine grain, a much stronger sun-glitter path, and stronger
  sub-surface glow through the lip.
- **Sun moved to a low side key** `(-0.82, 0.44, 0.20)`: the rider is now side-lit and readable,
  shadows stretch across the wave and the beach, and the water gets a proper glitter field.
  Added a warm sand-bounce fill from behind the camera + a cool rim light; hemi rebalanced.
- **Sky/fog/exposure/grade**: sky reaches full blue by 35° elevation instead of 55°, fog pushed to
  520-2500 m (ocean 300-1500) so the beach is no longer dissolved, exposure 0.98 → 1.06,
  saturation 1.14 → 1.24, bloom 0.44/0.62/0.80.
- **Lip rebuilt**: fatter curl (R = 18% of wave height, 1.25-3.0 m), 13 sweep segments, sections
  peel away down the line so the crest is not a solid fence, and the shader now renders it as
  water — jade body, churning white where it is thrown, dark glassy underside, crisp edge,
  faded out past 120 m so it stops veiling the face.
- **Beach**: procedural sand-grain/ripple canvas texture (repeat 34x170) on the sand, deeper wet
  band, warmer dry sand, greener vegetation line. Clouds are warm-white cumulus now.
- **Camera**: tighter and lower (dist 7.7→6.5, h 3.0→2.45, ahead 20.5→16.5, fov 60→56) — the
  rider is ~35% bigger and the wave dominates the frame; aerial/tube/wipeout rigs scaled to match.
- **Menu**: blurred translucent panel over a darker vignette, attract camera re-aimed down the
  line toward the beach so the world is visible behind the panel.
- **Trick HUD** only turns green ("RELEASE - LAND IT") once a spin or flip has actually started.
- **Far-field swell lines** softened to one gentle set line instead of two hard scratches.

### Verified with shot.mjs
Menu, ride, carve up/down, aerial + spin counter, beach view, `#all`. Zero console errors.

### Still weak — start the next round here (be honest)
- **The lower half of the wave face is still a smooth gradient.** The ripple normals only bite in
  the mid-field; within ~8 m of the camera the surface is still too smooth, and the near-lip
  quarter of the wall is pale. It needs higher-frequency detail and a darker, more saturated
  face colour near the bottom of the frame.
- **The lip is better but still not a barrel.** It reads as a curling edge now, not a hollow
  tube. There is no hood/curtain mesh over the rider inside a tube, so the tube moment is still
  only "camera tucks in + slow-mo".
- **The composition is still water-heavy.** At mid-face height the left 50% of the frame is open
  sea; the tropical set (palms, huts, lighthouse, cliffs) is only visible when you carve high.
  A more inboard camera, or a shoreline that bends into the frame, would fix it.
- **The surfer is still the weakest model in the frame**: blocky torso, no shirt detail, no
  board shorts, and the limbs read as sticks at speed. Needs a proper stylised character pass.
- **Clouds are flat-shaded icosahedra** — brighter now, but still blobs, not cumulus silhouettes.
- **No hazard telegraph in the HUD** (rocks/jellies are visible but small and unmarked in your lane).
- **Score targets are still estimated, not measured** by a bot that actually plays the level.
- **Audio is sparse**: no music bed, no crowd, no carve whoosh on a direction change.
- **The sand texture repeats visibly** in the mid-distance (34x170 tiling) — needs a second,
  larger-scale variation layer.
