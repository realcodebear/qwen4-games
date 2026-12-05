# Sheepdog Round-Up - round notes

## Old rounds (kept in `history/`)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - R7**: 13 levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R8 - R10**: the **bull**, golden fleece pickups, **the gale** (wind, rain,
  lightning), levels 11-13. Shake + hit-stop, danger rings, sward grass, decals.
- **R11 - R12**: ground detail in the FRAGMENT SHADER, `camClear()` boom walk,
  warm reticle + chevron, prize-ewe rosette, trees pushed to a 13 m band.
- **R13**: the **magpie** (steal minigame), **the RALLY**, levels 14-16.
- **R14**: dog tail / coat pass, balance.
- **R15**: playthrough polish, farm track can no longer enter the paddock, night
  rebalanced, dev helpers (`__ray`, `__look`, `__free`) kept for the harness.
- **R16**: dog rebuilt (short body, high head, red bandana), THREE-QUARTER chase
  rig, one-press-to-play, **THE CALL** endgame mechanic (autopilot 80 s fail ->
  74.8 s win), sky bounce lifted, minimap wedge, level-select tags fixed.

## Round 17 (this round) - focus: VISUAL QUALITY & ART DIRECTION
Shot log: title, brief, 8 play passes, freecam studies of the dog from four
angles, a bark sequence frame-by-frame, a full `herd:` autopilot to the win
card, the level select, golden hour (L5) and night (L16).
**Zero console errors in every pass.**

### The 10 worst problems found this round
1. **The whole frame was one acid-green hue.** Every sky bounce used a screaming
   yellow-green ground colour (`0x55851f`), which flooded every upward face with
   lime. No value range, no temperature range - it read as an untextured
   prototype no matter how much detail was in the models.
2. **Bloom was on the whole meadow.** Strength 0.34 / threshold 0.9 put the
   sunlit sward over the knee, so the field hazed itself into a bright wash.
3. **There was no atmosphere.** Fog started at 210 m, i.e. past the entire
   paddock, so the far fence, the barn and the hills were as crisp as the grass
   under the dog. Zero depth cues.
4. **The bark had NO visual at all.** Verified in code, not guessed: the four
   R16 shockwaves were only ever drawn inside the `looseCount() <= 3` CALL
   branch. A normal bark was a sound and a 0.2 s sprite. The core verb produced
   nothing on screen 95% of the time.
5. **The chase rig's offset was applied to the wrong axis.** `camYaw` IS the
   movement basis and the boom was parked at `camYaw`, so the two lerps
   cancelled and left a steady **9 degrees** - the dog ran straight away from
   the lens every single frame regardless of what `CAM_OFF` said. This is the
   real reason "it does not read as a dog" has survived eight rounds.
6. **Every sheep wore a fat red / orange / pink slab flat on its back.** From a
   camera that is always above, that is a bright paint stain on every white
   ewe: the flock read as popcorn with blood on it.
7. **The grass was pencil scratch, not grass.** Clumps were lerped 22% towards a
   bright tuft green AND given a full-brightness emissive lift, so 15 000 clumps
   of light-green strokes sat on the sward as the brightest thing on the field.
8. **HUD debug-look**: the stamina / bark icons were emoji the font does not
   have (they drew as tofu boxes), labels were 9.5 px letter-spaced caps, and
   the numeric readout jittered. The whole panel read as a debug overlay.
9. **The dog's tail brush floated.** The dark root was a 0.2 m stub hidden
   behind the rump, so the cream tip appeared detached in mid-air (confirmed in
   a close freecam shot). The bandana sat on the shoulder blades and read as a
   red saddle; the head blaze was 0.26 m wide and invisible at 20 m.
10. **The minimap was a flat green plate.** No structure, no orientation, and
    the dark-and-white-keyline dog wedge still read as the letter "A".

### What changed
- **A real colour grade pass.** New `ShaderPass` between bloom and OutputPass:
  split-tone (cool blue-green shade, warm straw highlights), a light filmic
  S-curve, saturation control and a soft vignette - all driven per
  time-of-day from `applyTod`, so night gets a heavy cool push and a stronger
  vignette and golden hour gets a warm one.
- **Palette rewritten.** Sky bounce ground colours desaturated to muted olive,
  suns warmed, skies re-graded, exposure dropped from 1.06 to 1.0 and lifted
  back only 7% by the grade.
- **Bloom** 0.34 / 0.9 -> 0.26 / 1.05: now only the sun disc, the gate beacon,
  gold pops and lightning bloom.
- **Fog pulled in** from 210/620 m to ~85-105/280-360 m in every time of day.
  The far end of the paddock now sits in real air.
- **THE CHASE RIG IS FIXED PROPERLY.** `camYaw` now tracks the dog's heading
  (movement basis, W is still up the screen) and a **separate `boomYaw =
  camYaw + CAM_OFF`** places the camera. Offset raised 0.36 -> 0.58 rad and the
  boom raised 7.7 -> 9.3 m over 11.3 m: a 28-degree look-down three-quarter
  angle. The dog's head, muzzle, ruff and flank are on screen every frame for
  the first time. FOV 62 -> 56 so the frame stops stretching.
- **The bark is a shockwave.** Four saturated NON-additive ground rings (they
  survive sunlit green, where additive gold read as a white swoosh) expanding to
  the real 21 m reach, a collar of kicked dust, 12 grass blades thrown up, the
  pooled flash light, the existing camera kick and WOOF.
- **Sheep marks moved off the top of the animal**: a small flank patch plus an
  amber ear tag and a tail tag. The flock is white wool again.
- **Dog pass**: coat lifted 0x26262f -> 0x33333f (it was a black cut-out in
  shade); the ruff is now a CROWN of cream puffs standing proud of the shoulders
  so there is a bright ring between the dark body and the dark head; the blaze
  is a wide stripe from between the ears down over the nose; the bandana moved
  to the throat with its wings forward (no more red saddle); the tail root is a
  proper tapered leg so the brush attaches.
- **Grass**: clump colour lerp 22% -> 10%, emissive lift cut to a third
  (`0x39682a` -> `0x1e3818`). The sward is a surface now, not a scribble.
- **HUD**: the two emoji icons are inline SVG (bolt, sheep head), the panel is
  238 px with 23 px bars and 11 px labels, and the readout is a fixed-width
  right-aligned column.
- **Minimap**: survey grid, a translucent view cone, and a cream / dark-outlined
  triangle with a red tip for the dog - unreadable as a letter at any size.
- **Night** darkened again (hemi 0.86 -> 0.70, exp 1.26 -> 1.12): it had drifted
  into "overcast afternoon". Still fully playable.

### Still weak (honest list for round 18)
- **The dog still only half-reads as a collie.** The rig is finally right, so the
  remaining problem is the MODEL: it is 20 interpenetrating boxes with hard
  seams, no taper between the rump / barrel / chest, and the legs are stubby.
  Next round should rebuild it as one continuous silhouette (fewer, larger,
  overlapping rounded forms) rather than another marking tweak.
- **Trees are still five species of green broccoli** with flat Lambert canopies.
  They are the largest objects in frame and the least considered. Needs a real
  canopy: layered lobes, two-tone (sun / shade) material, a few bare-branch
  silhouettes, and bark with some value break-up.
- **No contact shadows under the sheep.** They have cast shadows from the sun but
  no soft blob, so on the flat they sit slightly on the grass; the dog has one
  and the sheep do not, which reads as an inconsistency.
- **The endgame is still slow** (R16 note, unfixed): the autopilot took 83 s on
  level 1 with the last ewe circling for ~25 s. The gateway funnel still only
  pulls when the sheep is inside `PEN.hw - 2`.
- **No music.** The bed is birds + wind + an occasional baa.
- **Sprint has no feedback** beyond the FOV punch: no dust trail, no speed
  streaks that actually show (the `#speed` overlay is masked almost to nothing).
- **The win camera frames the pen off to one side** and leaves half the frame
  empty grass.
- Difficulty is still "more hazards"; only the rally and the CALL change a rule.
