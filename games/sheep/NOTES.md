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
  patches, chain bonus, pen-as-a-transform, five time-of-day looks, wind sway,
  hit-stop / shake / vignette / toasts, victory camera, `#all` unlock, save file.
- **R4**: mostly tuning and bug-fixing on top of R3 (see `history/sheep_r05`);
  the game was playable but flat, grey and hard to read.

## Round 5 (this round) - focus: full playthrough polish
Zero console errors, 60 fps on the heaviest level (Grand Final, 15 head).

### The 10 worst problems I found this round
1. **The whole game was grey.** ACES tone mapping + a white horizon band +
   pale fog turned a "cheerful voxel farm" into a washed-out prototype: blue
   sky nowhere, greens muddy, white wool reading as concrete.
2. **The dog was unreadable.** An all-white box that looked like a washing
   machine from behind, with a detached floating tail slab and rabbit ears.
   At 2 m tall next to a 1.95 m fence it was also the wrong size.
3. **Grass read as litter.** Tufts were tall, dark, randomly rolled boxes
   scattered over the field, plus loose grey rocks and single pink cubes:
   the meadow looked like it had been swept with confetti.
4. **Sheep were grey boulders.** A weighted-random tint produced grey and
   blue-grey animals with no faces visible; you could not tell a sheep from a
   rock at 20 m, and half the flock looked identical.
5. **Nothing in the 3D view pointed at the objective.** The HUD had a compass
   and a minimap, but when the flock was behind a tree line there was no cue
   at all, and the beacon over the gate was two floating yellow cards.
6. **Bark and the dog marker looked like rendering bugs.** A 13 m wide pale
   annulus on every bark, and a big soft cream disc under the dog that read
   as a bald patch on the grass.
7. **The camera was too low and popped trees.** Whole trees snapped out of
   existence within an 18 m radius, and the dog filled a third of the screen.
8. **Results cards were semi-transparent and the stars were missing.** The
   pop-in animation started at opacity 0 and the star delays were long enough
   that a screenshot (or a fast player) saw an empty panel with no score chips.
9. **The game was silent.** No wind, no birds, one identical baa clip, no
   tension under the clock. R3 flagged this and nothing had been done.
10. **Rough edges in the loop.** "Best time!" compared remaining against
    elapsed and could never fire; the head-count denominator dropped when the
    wolf ate one (4/6 became 4/5); toasts, warnings and pops survived a
    restart; the title camera orbited an empty field; no Enter/R shortcuts.

### What changed
- **Colour pipeline rewritten.** `NeutralToneMapping` instead of ACES, a real
  blue sky gradient (the deep colour only starts above 26 deg now, so the
  visible band is sky and not haze), a saturated ground palette, fog pushed
  out to 210-620 m, and per-time-of-day light rebalanced. Night lifted so the
  Grand Final is playable, and the hill bands got their brightness moved onto
  the shared material colour so dusk/night actually go dark.
- **The dog was rebuilt**: a long, low, narrow border collie - black saddle
  and head, white ruff, belly, socks, haunches and tail brush, red collar with
  a gold tag, folding ears, a two-segment curved tail, proper leg swing, a
  forward lean into a sprint, squash-and-stretch on the bark, and a head that
  idles and looks around. Scaled to 0.94 so it is a dog and not a fridge, and
  it owns its materials so the cream picks up an emissive glow at dusk/night.
- **Ground cover rewritten**: tufts are 3-5 thin upright blades leaning out of
  one point, brighter than the ground, no random roll; rocks are fewer and
  half-buried; flowers only in tight patches. Same instanced + wind shader.
- **Sheep palette** is a weighted draw from six warm wool colours (cream,
  fawn, moor grey, dark) with light/shade variation, and half the flock wears
  a coloured saddle mark plus an ear tag so individuals read from behind.
- **Guidance everywhere**: a golden light shaft + halo + spinning diamond over
  the gateway that flares while a sheep is working in, a bobbing chevron over
  the nearest loose sheep, and HUD arrows pinned to the rim of the screen for
  the flock, the gate, wolves and charging rams.
- **Bark** is now a fast thin shockwave plus a dust puff and a scatter of cut
  grass; the dog's ground marker is a small dashed reticle that turns red when
  it is stunned.
- **Camera** pulled back and raised (12.9 m / 8.4 m, fov 62 -> 68 sprinting)
  with more look-ahead, and trees now *fade* based on the distance from the
  trunk to the dog-to-camera segment instead of popping.
- **Results cards** are opaque from the first frame, show par / best / score
  chips and a "New best time" line, the stars pop in 50 ms apart, and the
  victory camera pushes the pen off-centre so the panel is not on top of it.
- **Audio**: a looping filtered-noise wind bed whose tone follows the time of
  day, random bird chirps by day, an occasional distant baa, and a low
  heart-beat under the final ten seconds. Every baa varies in pitch, vibrato
  and length (lambs squeak higher).
- **Herding fixes** (the thing R3 said was still weak):
  - a fleeing sheep **slides along a fence instead of pinning itself in a
    corner** - this was the single biggest cause of stalled rounds;
  - hard pressure when the dog is within 4.5 m;
  - sheep tire much faster and are slower overall, so a walking dog can catch
    one (sprint stamina 24 -> 17/s drain, 20 -> 26/s regen);
  - a **stray heads back for the flock** after 14 m, and a sheep that has been
    left alone for a few seconds walks **home to the gate** (faster and with a
    higher top speed when only three or fewer are left), so a round can never
    die in a far corner;
  - the **gateway funnel works on both sides of the wall** - previously it
    only pulled while the sheep was outside, so a calm ewe would stop dead in
    the gateway and the round would not finish.
- **Loop polish**: head count is the round's starting head count; restart
  clears toasts, warnings, pops, chain and banners; Enter starts and R
  restarts from any card; the title camera orbits the flock with the look-at
  pushed sideways so the sheep sit beside the card; the title shows the next
  round and its best time; the brief shows best time and best score; best
  times are now stored as elapsed seconds (lower is better) under a new save
  key.

### Still weak (honest list for round 6)
- **The dumb bot in shot.mjs is still a bad player.** It wins round 1 in 19-30 s
  on a good run and then spends a whole minute chasing one ewe from corner to
  corner without ever getting behind it, so the times in this file are NOT a
  measure of difficulty. It never lets a sheep settle, which also means the
  new homing behaviour barely gets to fire in a bot run. Pars have not been
  re-measured against a human.
- **The dog model is boxy in close-up.** It reads well at chase distance and in
  profile, but up close the block joints show and the ears are stiff.
- **No crowd separation outside the pen.** Twelve fleeing sheep still merge
  into one wool mass; only the penned ones keep personal space.
- **Crows are still hard to see.** They are 1.7x bigger now but they are black
  on a dark tree line at dusk; a shadow telegraph on the ground during a dive
  would help more than scale.
- **The light shaft over the gate is very strong up close** and washes out the
  PEN board when you stand in the gateway.
- **No music**, only ambience. The win/fail stings are arpeggios, not a theme.
- **Levels 7-10 are unverified by a good player.** They were tuned against the
  bot; a human may find the wolf + ram + crow combination unfair on 9.
- **The minimap is 152 px and gets crowded** with 15 head plus hazards; it
  could use a zoomed/outlined view when the pen is off it.
