# Sheepdog Round-Up - round notes

## Old rounds (kept in `history/`)
- **R1/R2**: voxel meadow, block terrain, 12 flocking sheep, pen + gate + race
  walls, bark/scatter, stamina, chase camera, Web Audio. R2 added ACES + bloom,
  a sky dome, voxel clouds, hill bands, noise ground palette, tufts/flowers,
  crop fields / woodland / haystacks / barn / windmill, glass HUD + minimap,
  hearts / BAA / dust on penning.
- **R3 - new content**: 10 levels with a curve (Sunny Meadow -> Grand Final),
  rams (rear + charge, stun), crows (dive + panic, bark to drive off), wolves
  (hunt/eat, bark to drive off), lambs that follow the dog, prize sheep, mud
  patches, chain bonus, hit-stop / shake / vignette / toasts, victory camera,
  `#all` unlock, save file.
- **R4/R5**: colour pipeline off ACES to Neutral tone mapping, the dog rebuilt
  as a long low collie, ground cover rewritten, warm wool palette, guidance
  everywhere (gate shaft + chevron + rim arrows), herding fixes (fence sliding,
  homing, gateway funnel both sides), audio bed (wind / birds / heart-beat),
  loop polish (Enter/R, head-count denominator, restart clears FX).

## Round 6 (this round) - focus: bugs, controls, camera, game feel
Zero console errors. Verified with shot.mjs: menu, brief, level select, first
10 s of play, walking, sprinting, bark, mid-game, night (L10), golden (L6),
win card, fail card, and a full bot round-up of round 1 (won in 19 s).

### The 10 worst problems I found this round
1. **The dog was an unreadable navy box.** `INK 0x2b3047` under a blue sky light
   is a blue-black; from the chase camera - the only view you ever get - it was
   a dark rectangle with no markings. Nothing said "dog".
2. **The clouds were grey slabs hanging over the top of the screen.** They were
   `MeshLambert` lit from above only, so the chase camera saw their *unlit
   undersides*: dark grey boxes clipped by the top edge of the frame.
3. **The grass read as green confetti.** ~20 000 evenly scattered isolated
   blades, 0.085 m wide and up to 0.46 m tall, brighter than the ground. The
   meadow looked like it had been swept with lawn clippings.
4. **The minimap was cut in half by the right edge of the screen.** `#mapWrap`
   shrink-to-fit computed 87 px wide while the canvas inside it was 152 px, so
   the whole disc overflowed the viewport and the label sat on top of it.
5. **The minimap never showed the pen.** A fixed 46 m window meant the pen was
   off-map on every level - the one thing you navigate to was missing.
6. **Shadows were near-black oil stains.** hemi 0.62 / fill 0.22 against a 3.2
   sun made every tree shadow a hard dark blob on the grass.
7. **The gate beacon was a blown-out white column.** Additive cylinder + halo +
   bloom read as a light leak / rendering bug, and it washed out the PEN board.
8. **The Grand Final was bright daylight under a night sky.** R5 had lifted
   night so much (sun 1.0, hemi 0.72, exp 1.16) that "night round-up" looked
   like noon with stars.
9. **Crows flew through the camera.** They orbited at y=11 at 1.7x scale while
   the camera sits at y~10, so a crow could fill the screen with a black wing.
10. **Controls felt floaty and the bark looked like chalk.** Camera yaw followed
    at 3.2/s (half a second of lag on every turn), there was no speed cue at
    all, and a bark drew a 15 m pale annulus on the grass.

### What changed
- **Dog readability rebuilt.** Warm charcoal coat (`0x3a2f26` / `0x1d1712`) -
  never blue-black. A **red working bandana** as a three-segment cape over the
  withers (the locator: a warm wedge you can find in a heap of wool at 20 m), a
  narrow cream dorsal stripe, a **white rump panel** on top of the hips, a white
  blaze over the skull, and a bigger white tail carried higher. Scale 0.94 -> 1.0.
- **Clouds**: strong emissive so the underside reads as bright cloud, 2x bigger,
  pushed out to 190-450 m and up to 62-108 m so they never loom over the frame.
- **Ground cover**: blades 35% thinner and 25% shorter, 3400 tuft attempts
  instead of 5200, colour lift cut from 0.55 to 0.34, and the density mask
  tightened so grass grows in fbm "lush" drifts instead of uniform grit. Rocks
  are mossy green, flowers are cream/buttercup/peach only.
- **Minimap**: explicit wrap width (it fits now) and a **zoom-to-fit radius**
  that always contains the dog *and* the pen, eased so it never jumps.
  Background darkened for contrast.
- **Lighting rebalanced**: hemi up / fill up and the sky colour desaturated on
  every daytime look, so shadows are soft green shade instead of black holes -
  and the wool stays warm cream instead of turning blue.
- **Night is night again** (sun 0.62 blue moonlight, hemi 0.52, exposure 1.24,
  darker fog) with the dog's glow raised to 0.44 and the gate lantern to 5.0 so
  it is still playable. Dusk trimmed to match.
- **Gate beacon toned down**: shaft opacity 0.2 -> 0.1, halo 0.55 -> 0.4 and
  smaller, diamond less blown out. It now reads as a goal, not a bug.
- **Camera and feel**: pulled back and raised (13.6 m / 9.6 m) with the look-at
  pushed 8.2 m ahead, so you see the field instead of the dog's back. Camera yaw
  follow 3.2 -> 6.5 (turns are instant). Sprint now pulls the camera back and
  opens the FOV to 70 **and** fades in radial speed streaks.
- **Bark**: two tight gold waves (3.6 m / 2.0 m) instead of a 15 m chalk circle,
  a bigger dust + cut-grass burst, a smaller WOOF! sprite, and a 45 ms hit-stop.
- **Crows**: orbit altitude 11 -> 15, radius 4-8 -> 7-12, scale 1.7 -> 1.4, and
  a hard push out of a 9 m sphere around the camera so they can never loom.
- **Hills** tinted towards a hazy blue-teal instead of the pale horizon colour -
  they were grey paper cut-outs. Sky gradient reaches its blue much sooner.
- **HUD**: the "CROW ATTACK!" banner moved to y=146 so it no longer covers the
  PEN/FLOCK pills; the stamina/bark bar icons no longer overlap their labels.

### Still weak (honest list for round 7)
- **The dog is still boxy and busy.** The red bandana + white rump + dorsal
  stripe make it findable, but up close the joints show and the rear reads a
  little like a saddlebag. A proper silhouette pass (fewer, larger shapes) is
  still the best remaining art win.
- **No crowd separation outside the pen** - twelve fleeing sheep still merge
  into one wool mass. This is still the biggest *gameplay* weakness.
- **Shot.mjs remains a bad player.** It won round 1 in 19 s and never lets a
  sheep settle, so the pars and the homing behaviour are still unmeasured
  against a human, and levels 7-10 are unverified.
- **No dive telegraph for crows.** The notes asked for a ground shadow during a
  dive; I only fixed their altitude/scale, so they are still hard to read.
- **Flower patches still read as light litter** at a distance, and the mud
  patches are hard-edged brown discs.
- **No music.** Ambience and stings only; the win/fail jingles are arpeggios.
- **Mud, rain and wind have no effect on the camera or audio**, so sprinting
  through mud feels the same as sprinting on grass apart from the speed.
