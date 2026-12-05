# Sheepdog Round-Up - round notes

## Old rounds (kept in `history/`)
- **R1** (`history/sheep_r02_index.html` is what R2 produced): voxel meadow, block
  terrain, 12 flocking sheep, pen + open gate + race walls, bark/scatter, stamina,
  chase camera, Web Audio, basic HUD.
- **R2 - visual pass**: ACES tone mapping + bloom, gradient sky dome with sun disc,
  voxel clouds and three hill bands, coherent-noise ground palette, patchy grass
  tufts and flowers, crop fields / woodland / haystacks / barn / windmill, terrain-
  hugging fences, gate beacon + PEN board, better dog and sheep models, glass HUD
  with a live minimap, hearts / BAA / dust on penning. No levels, no fail state.

## Round 3 (this round) - focus: NEW CONTENT (levels, enemies, mechanics)
Zero console errors, ~60 fps on the heaviest level in headless Chrome.

### The 10 worst problems found this round
1. **No levels, no progression, no fail state.** One endless round: no timer limit,
   no stars, no unlocks, no reason to play twice. Biggest gap in the whole game.
2. **The camera pointed the wrong way when play started.** The menu orbit left
   `camYaw` facing away from the flock, so the first press of W ran the dog into
   the outer fence, 40 m away from the sheep. Instantly "broken" feel.
3. **The ground was a checkerboard of blocks with terrace steps.** Quantised 0.5 m
   columns produced long step edges and self-shadow bands across the meadow.
4. **The pen only existed in one place, axis-aligned.** Every level would look the
   same; the goal could not be put anywhere else in the field.
5. **The world beyond the fence vanished.** `buildDistantFarm`/`buildLandmarks`/
   outer tufts were never called after the refactor of the static world - no barn,
   no windmill, no crop fields, bare green plane to the horizon.
6. **Fog swallowed the whole scene.** Near 70-80 m turned everything past the
   first tree into white haze; the meadow read as a washed-out prototype.
7. **Nothing in the world moved except the clouds.** No wind, no birds, no lantern;
   the meadow felt frozen and the night/dusk levels were unreadably dark.
8. **Sheep were one white mass.** All 12 identical, rams/crows/wolves did not exist,
   so every round was the same 60 seconds of the same shapes.
9. **The dog was unreadable.** A black saddle plus a black head from behind = a dark
   blob; no ground marker, so the player lost track of themselves in tall grass.
10. **HUD had no stakes.** Only "0/12" and an elapsed count-up: no limit, no threat
    information, no score, no feedback for anything except penning.

### What changed
- **10 levels** with a real curve: Sunny Meadow, The Long Chute (race walls), Mud
  Hollow, Lambs Abroad, Ram Territory, Crows Overhead, Wolf at the Fence, The Far
  Corner, Dusk Round-Up, Grand Final (night). Each adds one new idea.
- **New creatures / mechanics**
  - **Rams**: wander, rear up with a red `!`, then charge; a hit stuns the dog
    (1 s), costs 30 stamina, hits stop, screen shake, BONK pop, flock panic.
    Dark wool + red band + horns so they are never mistaken for sheep.
  - **Crows**: circle a target sheep, dive, and burst the flock apart; barking
    near one drives it off for +100.
  - **Wolves**: hunt the flock, eat a sheep if they reach one (objective drops,
    red HUD dot, red vignette), but *sheep flee from wolves too* so they can be
    used to drive the flock. The dog scares them off (+60); after a catch the wolf
    stops to feed for 4 s - the window to run it off.
  - **Lambs** follow the dog like ducklings (walk slowly, they trail you in, +150).
  - **Prize sheep** with a blue ribbon and saddle: skittish, +250.
  - **Mud**: dished ground, wet disc + puddles + crust + reeds; slows dog and
    sheep by ~50 % and kicks up brown splashes.
  - **Chain bonus**: penning within 7 s of the last sheep multiplies the score up
    to x5, with a toast per sheep.
- **Level flow**: title -> level select (stars, best times, hazard tags, locks) ->
  briefing card (head count, time limit, par, hazard chips, tip) -> play ->
  win (stars + score + Next/Retry/Levels) or fail (time up / flock eaten) ->
  instant retry. Pause on Esc. `#all` unlocks everything. localStorage save.
- **Pen is now a transform**: any position, any angle, gate on the local -X side;
  walls, collision, funnel, minimap, ground flattening and the trodden trail all
  follow it. The whole world (ground, tufts, trees, fence, pen, mud, animals) is
  rebuilt per level and disposed afterwards.
- **Ground**: one smooth vertex-coloured surface (168 segments) instead of 20 k
  blocks - no terraces, no self-shadow bands, and the voxel identity now lives in
  the props, fences and animals.
- **Five time-of-day looks** (noon / morning / golden / dusk / night) drive the
  sky, sun, fog, clouds, hill tint and exposure; night adds stars and a warm
  **gate lantern** point light so the goal glows in the dark.
- **Wind**: tufts and flowers sway in a travelling wave via a small
  `onBeforeCompile` patch on the instanced materials.
- **Feel**: dog ground ring, sprint FOV kick, hit-stop, hurt vignette, warning
  banner, toasts, mud splashes, feather/wool/confetti bit pool (260 instanced,
  coloured per particle), confetti on the win, chime that climbs with the count.
- **HUD**: running score + chain multiplier, a blue FLOCK pill (distance + arrow,
  because the gold pen arrow is useless when the sheep are behind you), lost
  sheep shown as red dots, countdown bar that turns red under 15 s.
- **Victory camera**: on win / fail the chase camera pulls back to 21 m, rises and
  slowly circles the pen instead of staying inside the sheep pile.
- **Herding retune**: fleeing sheep now arc instead of snapping (turn rate down),
  sprint for ~2 s then tire, and the open gate pulls in scared *and* calm nearby
  sheep. The dumb auto-bot in shot.mjs finishes round 1 with ~50 s to spare.
- **shot.mjs**: the herd bot now reads the gate position from `__dbg`, uses
  `target` instead of a hard-coded 12, sprints when far, and keeps pressing.

### Still weak (honest list for round 4)
- **Herding is still fiddly.** A single sheep pinned in a corner takes ages; the
  bot needed 90 s for 6 head. A "flank" assist (sheep pushed sideways when the dog
  is beside them) or a stronger gate funnel would help more than more tuning.
- **No on-screen (world-space) cue for the flock.** The HUD now has a FLOCK pill
  with an arrow, but nothing in the 3D view points at them; a floating marker over
  the nearest sheep when it is out of view would be the next step.
- **Sheep silhouettes are still lumpy** from directly behind - the fluff bumps
  merge into one blob at distance; they only read as individuals by colour now.
- **Crows and rams are visually small** at chase-camera distance; a threat that
  matters should read at 30 m (bigger, or a ground shadow telegraph).
- **The camera can still clip into a tree canopy** on tight turns near the fence;
  the occluder hysteresis radius is tuned for the old camera height.
- **Levels are re-tuned by feel, not measured.** Times/pars come from dumb-bot runs;
  a human will find round 1 too easy and round 10 possibly unfair.
- **No music / ambience**; the Web Audio layer is event-only, and the sheep baa is
  the same clip every time.
- **The pen can hold 15 sheep and they overlap** - no crowd separation inside the
  pen, so a full pen looks like one wool pile.
