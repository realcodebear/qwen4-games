# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash, Shift/RMB dash-roll with i-frames. Clear 2-3 WAVES -> portal opens -> ride it down.
**20 hand-built depths** + Endless, 6 biome palettes, hazard terrain, an unlit-depth mode,
17 foe families incl. ELITES with affixes, per-depth **BOUNTIES**, a between-depth boon draft, a
relic altar, score + best-per-depth, stars, localStorage.
`#all` = all unlocked, `#lvlN` jumps straight to a depth.

## Earlier rounds (compressed)
- **R0-R3** skeleton (menu/select/play/win/lose, pooled particles, WebAudio, endless), floor+wall
  texture, camera, sword-trail shader, telegraph rings, pause, combo, coins; warm/cool light rig +
  colour grade (**grade must run BEFORE bloom** or the frame renders half dark); 12 depths, 6
  biomes, relic altar, boss dais.
- **R4-R6** boon draft, traps + lava, full sound design + reverb, boss phase two, per-family death
  VFX, second wind; legibility pass; **ring-discipline AI** (only 1-3 foes close in, the rest
  orbit) — the single best change to the fights.
- **R7-R8** killed every placeholder look; BULWARK (frontal block, flank for 2.5x), SPLITTER,
  BONEWRIGHT, THE GRINDER, UNLIT DEPTHS, depths 13-16.
- **R9-R10** lens 8.85 m + a **screen-space solver** that keeps the knight in a fixed box; the
  lighting rig was inverted (fire is the key), the floor darkened and wetted, the slash became a
  narrow streak, pillars fade on line of sight.
- **R11-R12** WAVES (every depth is several companies), score + best-per-depth, economy, chain
  payouts; the camera pitch argument settled at ~44 deg, hero rebuilt against a silhouette test,
  3-wave roster on every depth.
- **R13** SPITTER (acid pools), MIMIC, BURROWER, **ELITES** with FRENZIED / WARDEN / VOLATILE
  affixes, depths 17-20, pincer waves, boss-count fix.
- **R14** combat-curve retune, roster nearly doubled at the front, **BOUNTIES** (two side goals per
  depth, ticked live), chain counter as a left-rail widget, **off-screen threat pips**.
- **R15** killed the additive white blob system; floating text clamped; sticky select footer.
- **R16** THE FIRST TEN SECONDS: the approach beat (first contact at 2.6 s instead of 1.9 s), a real
  reticle with a "swing now" amber state, hit markers + whiffs, aim assist, a lens-locked parapet
  to fill the dead foreground, spawn tells changed from rune discs to embers, one enemy at a time
  in the opening arc.

## Round 17 — ART DIRECTION: THE FRAME, THE HERO'S BACK, THE HUD
Brief: nothing may look placeholder, flat or debug-like. I shot the menu, depth 1 at rest and
mid-fight, depth 3 (bone + traps), depth 5 (boss) and depth 20 (golem), and looked at every PNG.

### The 10 worst problems I saw
1. **THE FRAME WAS A FLOOR PLAN.** At 42.6 deg of pitch the camera looked down at the arena: the
   far wall was a 60 px strip of brick at the very top, the braziers and the portal arch were
   cropped off, and the knight was a top-down lozenge. No shot in seven rounds has looked like a
   room.
2. **THE KNIGHT WAS 132 px IN A 720 px FRAME** with a third of the picture as empty floor.
3. **THE FOREGROUND WAS A BLACK PASTE-ON.** R16's parapet was an unlit silhouette with a random
   jagged top edge — a letterbox, not architecture, and it sat on the menu and every panel too.
4. **THE HERO'S BACK — the view on screen for 100% of the game — was two grey slabs and a red
   cone.** Listed as the top weakness in R16's notes and untouched by anyone for six rounds.
5. **THE CURSOR WAS A MUDDY TAN COIN.** Additive white over warm brown floor gives washed tan; in
   every screenshot it read as a button or a stain, not "your aim is here".
6. **THE SLASH WAKE WAS A CREAM SMEAR** — a fat beige comma painted on the floor after every swing.
7. **THE HUD WAS THREE FLOATING STRIPS** with 10 px grey bounty chips: three pieces of debug UI
   instead of one objective readout.
8. **THE BOSS BAR LANDED ON TOP OF THE HUD** on every boss depth and hid the bounty row.
9. **THE SPIKE TRAPS WERE LEVEL-EDITOR GIZMOS**: a hard 26-segment additive vector circle in
   fire-engine orange, with polished-steel spikes brighter than the hero.
10. **THE MENU WAS MISFRAMED** — the subtitle sat behind the knight's plume and the foreground
    band smudged the bottom of the title screen and the panels.

### What I changed
- **THE LENS DROPS (1, 2).** `camDir` pitch 42.6 deg -> **34 deg**, base distance 7.85 -> **6.95 m**.
  Bodies and blades get volume, the far wall / arch / braziers frame the top of the shot, and the
  knight projects ~25% larger. This is the single biggest visual change in the round; it makes the
  game look like a different title.
- **THE PARAPET IS BUILT (3).** Drawn merlon by merlon: a cold back course seen through the gaps in
  a warm-lit front course, real mortar joints and staggered seams, per-block value jitter, a warm
  lamp rake under every arris, chipped corners, and the whole thing drawn slightly out of focus
  (it is 1.6 m from the lens, the fight is 7 m away). Held to the bottom **11%** of the frame so it
  never eats the playfield, and **hidden outside play/pause** so it stops smudging the menu.
- **THE BACK IS A KNIGHT'S BACK (4).** A leather **scabbard** slung hip-to-shoulder with a gilded
  throat, bail and chape; a **gilded hem** on the cape so the red shape has an edge; a raised spine
  ridge plus a heraldic gold mark on the back plate; **gold trim on the rear edge of both pauldron
  lames** — two gold arcs is the difference between "armour" and "grey slab".
- **THE RETICLE HAS A KEYLINE (5).** Black under bright, on NORMAL blending, so it holds contrast on
  stone, lava, bone and a foe's body alike. Bigger, with four corner brackets.
- **THE WAKE IS AN EDGE (6).** Radius 2.55 -> 2.04 m, arc 1.85 -> 1.50 rad, alpha 0.62 -> 0.50, and
  the white now lives only on the leading lip instead of across the band.
- **ONE QUEST PLATE (7).** Depth / wave bar / bounties are a single carved panel with gilded rules
  between the rows. Bounty chips are 12 px gilded chips with a plunder diamond and a lit crown when
  ticked.
- **BOSS BAR MOVED (8)** to 150 px and narrowed to 400 px so it clears the taller plate.
- **TRAPS ARE LIGHT, NOT SHAPES (9).** The tell is a soft radial heat glow instead of a ring
  geometry; the spikes are dull iron (0xb8c2d4 -> 0x6d7480) and the grate is warm iron instead of a
  black hole.
- **MENU FRAMING (10).** `lookAt.y` 1.35 -> 2.55: the hero drops out of the title block and
  "DESCEND · CLEAVE · PLUNDER" is readable.
- **BONE VALUE.** Skeletons went 0xa89b7c -> 0x7d7359; in the Bone Gallery they were rendering
  cream and out-valuing the hero as unpainted mannequins.

### Verified headlessly
menu, select, depth 1 at rest / moving / slashing / dashing, depth 3 (traps + bone), depth 5 (boss
bar), depth 20 (golem + banners), pause/resume/R. **Zero console errors on every route.**

## What is still weak (honest, for round 18)
- **THE FLOOR IS STILL ONE TILING.** It reads much better now because the lens shows the walls, but
  it is still a uniform brick repeat with no large-scale variation, no wear paths, no inlay and no
  reflective wet sheen. It is the biggest remaining flatness in the frame.
- **THE PARAPET IS STILL A CANVAS, NOT GEOMETRY.** It reads as a foreground ledge now, but it has no
  parallax and no lighting response, and it will still read as a paste-on if the camera ever pitches
  hard. It should be real geometry with the torch rig on it.
- **NO ATMOSPHERE IN THE AIR.** No volumetric haze, no dust in the torch beams, no god rays from the
  arch. The room is lit but the air is empty, which is why mid-distance still reads flat even with
  the better lens.
- **THE FOES ARE STILL UNTEXTURED SOLIDS.** Slimes are two spheres and a glint; skeletons are boxes.
  Nothing has a surface — no grime, no gradient, no rim light of its own.
- **CORNER FRAMING IS STILL BAD** (unchanged since R15): `camTarget.x` clamps 4.2 m off each side
  wall, so a knight in a corner is pushed off-centre with a pale wall in shot.
- **THE LOWER PITCH MAY HURT READABILITY.** Foes behind a pillar are occluded more than at 44 deg;
  the pillar LOS fade exists but nobody has re-tested it at 34 deg, and the off-screen pips are
  doing more work than they were.
- **BOUNTIES ARE STILL NOT A REWARD LOOP** (unchanged since R14) and **THERE ARE STILL NO
  DIFFICULTY OPTIONS, NO TOUCH OR GAMEPAD** (unchanged since R11).
- **HEALTH NUMBERS ARE STILL UNTUNED BY HAND** — the bot never misses.
