# Sheepdog Round-Up - round notes

## Old rounds (summarised)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - R7**: 13 levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R8 - R12**: the bull, golden fleece, the gale, levels 11-13, the ground
  detail FRAGMENT SHADER, `camClear()`, prize-ewe rosette, tree band.
- **R13/R14**: the magpie (steal minigame), THE RALLY, levels 14-16, dog coat pass.
- **R15 - R18**: playthrough polish, THREE-QUARTER chase rig, one-press-to-play,
  THE CALL, minimap wedge, level-select tags, VISUAL PASS, THE CREEK.
- **R19 - R22**: gate waypoint, per-sheep identity, DOG COATS, HURRY, the gold
  CALL, rebuilt level select, light rig de-blued, screen-constant pops, crowd
  rig, the gateway is not blockable, gauges as recessed tracks, trees with
  tapering trunks, no ground marker under the dog.
- **R23**: THE FOX + its den, hay bales + trough as solid props, sprint made a
  resource, the 8x3 level grid.
- **R24**: BONUS GOALS (three live side objectives per round, saved per level),
  the saddle deleted, flock tonal variety, bark juice, mid-paddock cleared,
  the mill rebuilt, HUD collisions, dog lifted for dusk.

## Round 25 (this round) - focus: FULL PLAYTHROUGH POLISH
Shot log: title, level select, round brief, first seconds, chase cam, sprint,
bark, pause, a 65 s `herd:` autopilot drive (twice), the win card, a forced win,
and four free-cam close-ups of the dog from the side and the front.
**Zero console errors in every pass.**

### The 10 worst problems found this round
1. **The dog was the ugliest object in the game.** Free-cam close-ups showed a
   near-straight cream plank tail sticking out of the rump like a bone, a skull
   bolted to the end of a neck at the wrong angle, and three red slabs on the
   haunches that read as wounds from the only camera angle ever used.
2. **A mid-paddock tree could hide the player completely.** Measured: the dog
   fully behind a conifer with the flock on the far side, frame full of trunk.
3. **The chain banner clipped mid-word** ("CHAIN x2 - PEN THE NEXT ON") in a
   13 px bar 196 px wide, and it carried no information the player needed.
4. **The win card advertised a system R24 deleted** ("New challenge cleared!").
5. **The fence-pin endgame** (open since R19): the last head can still stand at
   speed 0 in the wedge between the pen wall and the paddock fence.
6. **The end of a round was slow.** Two autopilot runs penned 0/6 in the first
   50 s; the round only started moving when the rally kicked in at three loose.
7. **The dog had no gait**: four sticks swinging about one pivot, rigid body,
   no neck, no spine flex - it moved like a toy on castors.
8. **The windmill is still clipped** by the top of the frame on the rounds where
   it is in shot, and still reads pale against the sky.
9. **The straw apron still spills** outside the pen with a hard polygon edge.
10. **No aerial perspective**: paddock, tree line and hills are three flat bands.

### What changed
- **THE DOG IS REBUILT (1, 7).** `buildDog()` is written from scratch on collie
  proportions: chest / tucked barrel / hindquarters, one slim topline ridge, a
  chest bib, a neck that carries the head clear of the backline, a narrow skull
  with a long tapered muzzle, a blaze from between the ears down over the nose,
  semi-pricked ears, eyes with a glint, four legs with shoulder and hip pivots,
  a thigh on the hinds and narrow socks. The R24 red is gone from the body -
  the coat colour now lives only on a slim collar with a brass tag and on the
  tail tip, so it is an anchor you can find in a heap of wool instead of a
  wound. **The tail is a scimitar**: four hard-turning joints that leave the hip,
  climb and hook forward over the croup, dark root, cream middle, coat tip.
- **THE GAIT IS AN ANIMAL'S (7).** Diagonal leg phasing that widens with pace,
  a spine that flexes and counter-rolls against the shoulders, a neck that
  compensates so the head stays level, a body bob, and a tail that lifts as the
  pace goes up.
- **THE CANOPY TEST IS 3D (2).** `updateOccluders()` measured the dog->camera
  line in 2D *and* required the camera to be below the tree top. The rig sits
  9.3 m up, so that clause was almost always false and a tree standing exactly
  between lens and dog never faded. The test now samples the HEIGHT of the sight
  line at the closest point and fades only if that height is inside the canopy.
- **THE CHAIN BAR IS A COUNTDOWN (3).** It reads `CHAIN x4 - 7s` (or `PEN ONE TO
  CHAIN`), nowrap, 8.5 px, inside the bar. No more clipped sentence.
- **THE WIN CARD TELLS THE TRUTH (4).** It now names the bonus goals that are
  new to the SAVE (`New bonus goals logged: First 3 in 40s + Chain x4`).
- **A FENCE-PIN WATCHDOG (5, 6).** Any rallied sheep outside the pen that has
  been nearly still for 2.5 s within 9 m of a wall now slides tangentially along
  that wall towards the gate line at 2.6 m/s with a dust puff. A waypoint cannot
  fix an animal leaning on a wall; moving it can. Measured after: the same
  autopilot that penned 0 in 50 s won round 1 in 27.5 s with a x5 chain.
- **Dead code out.** The 237-line R24 `buildDog()` is gone, not commented.

### Still weak (honest list for round 26)
- **The dog is much better but not beautiful.** The head is still boxy, the
  ears do not fold, there is no ear-twitch or look-at-the-sheep head turn, and
  from dead behind the coat collar pokes out one side as a small red sliver.
- **The windmill is still clipped and still pale (8).** Untouched this round.
- **The straw apron spill and the hard-edged mud disc (9)** are untouched.
- **No aerial haze (10)** - the three flat bands are still three flat bands.
- **The grass is still very noisy**: dark green blotch litter over bright green
  reads as camouflage from the chase camera and lowers the contrast between
  white wool and ground.
- **The flock still heaps at the gateway.** Separation is a positional push with
  no lane / queue behaviour, so 13 head still interpenetrate at the gate.
- **Bonus goals are not tuned per level** (`Score 2500`, `Chain x4` are trivial
  on 6-head rounds and near-impossible on 18).
- **Round 1 is still too easy to stall**: the first 30 s are mostly jogging with
  no pressure. A first-round tutorial beat (or a closer flock start) would help.
- **Level-select hazard chips wrap badly** on 3-word hazard names (round 15, 22).
- **No bark sound for the CALL endgame** and the fox still has no call of its own.
