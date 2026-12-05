# Sheepdog Round-Up - round notes

## Old rounds (kept in `history/`)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  hill bands, crop fields / woodland / haystacks / barn / windmill, glass HUD +
  minimap, hearts / BAA / dust on penning.
- **R3 - content**: 10 levels with a curve, rams, crows, wolves, lambs, prize
  sheep, mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R4/R5**: Neutral tone mapping, collie rebuild, ground cover rewrite, warm
  wool palette, guidance everywhere, herding fixes, audio bed, loop polish.
- **R6 - bugs / controls / camera**: warm charcoal dog + red bandana, clouds,
  soft shadows, real night, camera pulled back with instant yaw, tight bark rings.
- **R7 - art direction**: ground palette + tiling detail texture, wind-aligned
  grass clumps, `rbox()` on every animal / leaf, five tree species, HUD panels.
- **R8 - new content**: the **bull** (rear tell -> 1.7 s charge, bark to swerve),
  **golden fleece** pickups (+250 / +6 s), the **gale** (wind pushes the flock,
  rain, lightning), three new levels (11-13, 13 rounds total), onboarding toasts,
  night-wool glow fix, HUD pip wrap fix, pen sign / tree fade fixes.

## Round 9 (this round) - focus: fun, depth, juice, readability
Zero console errors. Verified with shot.mjs: title, brief, first seconds, walk,
sprint (stamina 100 -> 73 with grass kick-up), bark, mid-round, level select,
Bull Pasture, Wind Over the Hill (storm), Wolf at the Fence (dusk), The Blackout
(night, storm, 16 head), the win card and the fail card.

### The 10 worst problems I saw at the start of the round
1. **The meadow was the worst thing on screen.** Every plant was a unit BOX, so
   the field read as 30 000 scattered green Lego chips / dark thorns. It was in
   every single frame and it was called out as the top art problem in R7 and R8.
2. **The dog was unreadable.** From the chase camera it was a small white box
   with a red stripe: no head, no ears, no tail. You could not find your own
   animal in a heap of sheep.
3. **The core action had no feel.** Running across grass kicked up nothing. No
   blades, no dust on the green, nothing to say "this animal is moving".
4. **Penning a sheep had no impact.** A chime and a heart, no shake, no
   hit-stop, no thump. A x5 chain sounded exactly like a x1.
5. **Toasts stacked under the minimap**, covering the map label and the level
   chip - the two things you look at while driving a flock.
6. **Bulls were scenery.** They only ever targeted the dog, so a careful player
   could walk past one and nothing happened. A brown box on green grass is also
   almost impossible to see among white sheep.
7. **Rain read as white scratches on the lens**, especially at night where the
   short fat bars were bright white dashes.
8. **The last few seconds were silent.** The clock ticked down with the same
   audio as the first minute - no tension ramp at all.
9. **The camera was too high and too far** (9.6 m up, 13.6 m back): you saw the
   top of the dog and a lot of empty grass, and the flock was squeezed at the
   horizon.
10. **Levels 11-13 were still unmeasured** and the flock could scatter into a
    shape the player could not read from that camera.

### What changed
- **Grass rebuilt (the big one).** New `bladeGeo`: two crossed, tapered,
  gently curved planes - a real blade with a point and see-through gaps - plus a
  `stemGeo` cylinder for flower stems. `makeInstanced()` now takes a geometry and
  a double-sided flag; every tuft, wisp and stem uses them. Blades are rooted at
  the ground (`y = terrainH - 0.04`) instead of centred, taller, wider, and
  lighter than the ground (lerp 0.26 -> 0.40, +0.05 lightness). `windify()`
  takes a geometry base height so the bend now eases from the roots
  (`amp = amp*amp*(1.4 - 0.4*amp)`) instead of translating the whole plant.
  The meadow reads as a meadow.
- **Dog readability**: `DOG_S` 1.0 -> 1.16, the player ring brightened
  (0.24 -> 0.44 base opacity) so you can always find yourself, and the chase
  camera lowered and pulled in (dist 13.6 -> 12.8, height 9.6 -> 8.3). The head,
  ears, bandana and tail brush now read from behind.
- **Grass kick-up**: running throws dust *and* 1-3 green blade bits from the
  ground behind the dog (3 when sprinting), so the run has weight. Mud still
  throws brown clods and a splat.
- **Penning has impact**: every sheep in adds screen shake
  (`0.14 + combo*0.06`) and hit-stop (`0.03 + combo*0.012`) plus a dust burst at
  the pen, so a x5 chain lands noticeably harder than a x1.
- **Bulls are a threat now**: while grazing a bull picks its victim - the dog if
  it is inside 13 m, otherwise the nearest loose sheep inside 11 m - rears at it
  and charges *that* point. A charge that passes within 4.5 m of a sheep panics
  it hard (2.6 s) and throws wool tufts, with a per-sheep cooldown so one pass
  cannot strobe the flock. A loose bull is now a reason to keep moving the flock,
  not a reason to walk around it.
- **Bull readability**: a hot orange additive dashed ring on the ground under
  every bull, dim while grazing, flaring and spinning faster while it rears or
  charges. You can now see where the danger is from the chase camera.
- **Toasts moved** to the empty left column under the round-up panel (they used
  to sit on top of the minimap). Slide-in direction flipped to match.
- **Rain retuned**: 420 short fat bars -> 760 long thin ones (0.022 x 1.05),
  opacity 0.34 -> 0.20, cooler colour. It reads as falling rain, not scratches.
- **Last-seconds tension audio**: under 15 s a woodblock tick fires every
  second, accelerating (1 s -> 0.34 s) and rising in pitch (760 -> 1240 Hz) over
  a low swelling note. The end of a round now sounds like the end of a round.

### Still weak (honest list for round 10)
- **Night is still a green daytime.** In The Blackout the ground stays a
  saturated mid-green while the trees and sky go properly dark. The ground needs
  a per-tod colour multiply (a `groundMul` in `applyTod`), not just less light.
- **The pen floor and the trodden trail are still flat beige slabs with hard
  polygon edges** - visible from the win camera as a big tan shape with a
  saw-tooth border. They need a soft alpha falloff or a noise-masked edge.
- **The PEN sign still reads as "P N"** - the gate posts overlap the middle of
  the board texture. Either move the board or cut a gap in the posts.
- **Bulls still have no onboarding for the new behaviour.** A player will not
  know the bull now charges the flock; the brief chip only mentions swerving.
- **Levels 11 and 13 are still unmeasured by a full autoplay.** The `herd` bot
  repeatedly stalls at 5/6 on level 1 (it clears its keys inside 1.8 m and cannot
  set up behind a fleeing ewe), so "the bot lost the last sheep" is a bot
  limitation, not proof the level is fair - but it also means I have no autoplay
  signal for the late game. A smarter bot (orbit to the gate side) would fix
  that for the next round.
- **Difficulty is still only "more hazards".** No level changes the *rule*: no
  closing gate, no moving target, no sheep that must be driven in a set order.
- **No music.** The ambience bed is birds + wind + an occasional baa.
- **Sheep are still one silhouette family** (no heavy-fleece vs shorn, no size
  range beyond lamb), and **grass is still individual instances** rather than a
  shader-driven ground with LOD.
- **No colour grade / contact AO** under the animals, so they still float a
  little on the new grass.
