# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash, Shift/RMB dash-roll with i-frames. Clear 3 WAVES -> portal opens -> ride it down.
**16 hand-built depths** + Endless, 6 biome palettes, hazard terrain, an unlit-depth mode,
a between-depth boon draft, a relic altar, score + best-per-depth, stars, localStorage.
`#all` = all unlocked, `#lvlN` jumps straight to a depth.

## Earlier rounds (compressed)
- **R0-R1** skeleton (menu/select/play/win/lose, pooled particles, WebAudio, endless), floor+wall
  texture, camera rebuild, sword-trail shader, telegraph rings, pause, combo, physical coins.
- **R2 (art)** warm/cool rig with real brazier lights, colour-grade ShaderPass (**must run BEFORE
  bloom** or the frame renders ~50% too dark), rebuilt hero and foes, contact shadows, gilded HUD.
- **R3 (content)** 12 depths, 6 biomes with their own palettes and props, 4 new foes, relic altar
  with 10 permanent relics, boss dais set piece.
- **R4 (fun)** boon draft after every depth, spike traps + lava pools, full sound design + crypt
  ambience, tighter camera, boss phase two, per-family death VFX, second wind.
- **R5 (polish)** fixed the stuck rune circle, brighter menu, iron-grate traps, de-saturated biomes,
  restyled the dash meter, legible locked cards, framed boss bar.
- **R6 (feel)** ring-discipline AI (only 1-3 foes close in, the rest orbit), hero rebuild v1,
  tighter/snappier camera, spawn waves, combat cadence.
- **R7 (art)** killed every placeholder look: the floor re-relieved, a real S-curve grade, hero
  rebuilt (capelet, crest, own key light), the 7-metre gold rune replaced by a pooled `flash()`,
  architecture pulled two stops down.
- **R8 (content)** BULWARK (frontal slashes BLOCKED, wall-bash = 1.7s stun, flank for 2.5x),
  SPLITTER, BONEWRIGHT (kites, raises 3 skeletons), THE GRINDER, UNLIT DEPTHS, depths 13-16,
  a teaching line for every new idea.
- **R9 (fun)** WAVES (every depth is 3 companies), score + best-per-depth, a real economy, a
  difficulty curve that is not flat, chain payouts, a wider camera, tamer bloom, magma under
  crust, an audio bus with a generated stone-chamber reverb, a tell on the bone mill.
- **R10 (art/length)** camera pitch 52->44 deg and the lens pulled in, the hero rebuilt against a
  written silhouette test (bright steel top, angular pauldrons, oxblood only as the cape behind),
  the unlit depth given a real moonshaft + drained floor, afterimages thinned, every depth made
  3 waves with a 3.1x roster on 1-2, score re-weighted toward the fight, HUD plaque positions.

## Round 11 (compressed) — CAMERA, CONTROLS, FIRST TEN SECONDS
Shot the whole flow, added `DBG.cam()` (aim point, lens distance, knight NDC). Base distance
10.4 -> 8.85, fov 50 -> 47, and a **screen-space solver** that moves the aim point until the
knight lands inside a box (he used to sit at 72% down the frame). Widening is now driven by the
FARTHEST live foe, not the average. The opening company spawns in an arc AHEAD of the knight.
Slash crescent rebuilt (0.80-3.05, 1.95 rad, 0.26 s), kills stamp soft stains instead of hard
ellipses, `beginDeath()` drops the world to 0.30 speed and pushes the lens in before the panel,
the dash gauge became a notched rune meter, one heart left bleeds a red vignette, and every
pillar fades out when it stands on the line of sight to the knight.

## Round 12 — ART DIRECTION: THE FLOOR, THE FIRE AND THE FRAME
Re-shot everything: menu, select, depth 1 / 3 / 8 / 16, an autoplayed win, the death panel, and
the boon draft. This round was about making the game look like a place instead of a diagram.

### The 10 worst problems I saw
1. **THE FLOOR WAS A VIOLET SLAB IN EVERY BIOME — AND IT WAS NOT THE LIGHTING.** Three rounds of
   notes blamed the hemisphere, the grade and the rim light. It was the "fake AO" overlay: a
   radial gradient of `rgba(5,4,10)` reaching **0.95 alpha** painted a near-opaque dark-BLUE ring
   over the outer third of every arena. Fixing that one texture changed every frame in the game.
2. **FOUR COOL LIGHTS AND TWO WARM ONES.** Hemisphere + moon key + cool fill + cyan rim all hit
   the same floor plane, while only the two braziers flanking the arch were real warm lights.
   The stone had one hue and no value structure.
3. **THE NEAR HALF OF EVERY ARENA WAS UNLIT.** All lamps are on the far and side walls, so the
   bottom third of the frame was dead stone under a 0.78 vignette.
4. **A HARD-EDGED WHITE WEDGE FOLLOWED THE SWORD.** The slash filled the whole annulus sector at
   0.55 additive — the most debug-looking thing left in the game.
5. **A HARD BLACK BAND ACROSS THE BOTTOM OF THE FRAME.** The camera regularly looked past the
   near parapet onto the unlit apron: pure black with a stone edge.
6. **PILLARS STILL FILLED THE FRAME.** They only faded within 5.5 m of the lens, which is behind
   the pillar by the time it fills a third of the shot.
7. **THE KNIGHT WAS A WHITE BOX.** Blue-grey plate under a cool ambient went chalk against a warm
   floor; the oxblood tabard hung below the belt so his chest was a pale napkin with a gold X.
8. **THE DEPTH SELECT WAS A BLACK VOID.** An opaque scrim over the crypt diorama plus seventeen
   identical brown rectangles — no way to tell the six biomes apart without reading.
9. **"THE GRINDING DARK" WAS THE BRIGHTEST ROOM IN THE GAME.** The lava SPILL discs ignored
   torchK, the bone mill was near-white with a hot emissive, and the moonlit fog was navy.
10. **THE SKELETONS WERE BRIGHTER THAN THE KNIGHT** (0xd8d2c0) — the Bone Gallery was paper
    cut-outs and the hero vanished into it. The banner quads were flat saturated cards too.

### What I changed
- **THE AO OVERLAY** is a warm-neutral shade at 0.66 max alpha that only bites in the last 15%.
- **THE LIGHT RIG IS INVERTED**: warm fire is the key (the two arch braziers are stronger, plus
  **four new real sconce point lights** with independent flicker phases), the hemisphere is 0.26
  and neutral, the moon key is warm-lerped, the cool fill is 0.05 and the cyan rim 0.09. The
  grade's cold-shadow push is 0.22 of a near-neutral slate and the warm highlight lift is stronger.
- **THE FLOOR** is darker, cooler and wetter (roughness 0.66, metalness 0.10) so the pools have
  somewhere to be bright; the knight's own spill is wider and the vignette is 0.42.
- **THE APRON FADES** into the fog colour instead of ending, so the crypt reads as a lit room in
  a dark mass. The near parapet/shell got a whisper of bounce emissive so they never crush to
  black. The lit fog is warm charcoal, the unlit fog neutral (was navy).
- **THE SLASH IS A STREAK OF AIR NOW**: a narrow band at the blade tip, hot at the leading lip,
  dying at both ends of the arc, at 0.62 alpha instead of a filled wedge.
- **PILLARS** fade inside a 1.6 m line-of-sight tube AND within 8.6 m of the lens, fade out fast
  and back slowly so they never pop.
- **HERO**: warm mid-value plate (the gilding is now the brightest value he owns), the oxblood
  tabard runs the full length of the torso as a heraldic stripe, key light weaker and further off
  axis so the plate keeps a lit and a shaded face.
- **MENU COMPOSITION**: 13.8 m / 9.4 m high / fov 50 -> 10.4 m / 6.5 m / fov 44 looking at the
  knight. He is the subject of the title screen now instead of a speck in a dark room.
- **DEPTH SELECT**: the diorama reads through the top, every card carries its biome colour down
  the left edge, under the icon and in the biome name, and the header is a ruled plaque.
- **DARK DEPTHS**: lava spill dimmed with the mode (new `glowFade` list), the mill aged two stops,
  the moonlight is slate not lilac. Skeletons, banners and the mill are all under the gilding in
  value now. Result panel scrim lightened so the room you died in is still visible.

Verified headlessly: menu, select, depths 1 / 3 / 8 / 16, an autoplayed clear, the win panel, the
death panel. **Zero console errors, 60 fps.**

## What is still weak (honest, for round 13)
- **THE FAR WALL IS NOW THE FLATTEST THING IN THE FRAME.** With the AO ring gone the masonry
  reads, but it is a large even field of mid-value warm brick with no variation, no grime and no
  silhouette against the ceiling. It needs relief: recessed panels, soot, a broken cornice.
- **THE FRAME IS STILL HALF EMPTY FLOOR WHEN THE ROOM IS QUIET.** The solver keeps the knight at
  NDC y ~ -0.2, but with no foes the lens settles at 8.85 m and the bottom 40% is bare stone.
  A quiet room should pull the lens IN, not out.
- **NO TOUCH OR GAMEPAD SUPPORT, NO DIFFICULTY OPTIONS** (unchanged since R11).
- **THE DEATH BEAT IS STILL 0.95 s OF NOTHING HAPPENING** — the foes freeze-frame around him.
- **WAVES 2 AND 3 STILL SPAWN FROM THE FAR HALF ONLY.** No pincer, nothing that arrives around you.
- **THE HERO IS STILL A STACK OF BOXES.** Better values, but from 44 degrees the pauldrons read
  as two grey slabs and the sword as a white line. A silhouette pass (or an inverted-hull outline)
  is the next real step.
- **THE FAR-CORNER FRAME IS STILL THE WORST FRAME.** The room clamp still caps the solver; the
  honest fix is architectural — a smaller arena, or walls that do not block a 44-degree lens.
- **COINS READ AS FLAT YELLOW ELLIPSES** on the floor; they need a real spin and an edge glint.
- **DEPTH 1 IS STILL ~11 SECONDS FOR A GOOD PLAYER.** Every length number here is a bot's floor.
