# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash, Shift/RMB dash-roll with i-frames. Survive 2-3 WAVES -> portal opens -> ride it down.
**16 hand-built depths** + Endless, 6 biome palettes, hazard terrain, an unlit-depth mode,
a between-depth boon draft, a relic altar, score + best-per-depth, stars, localStorage.
`#all` = all unlocked, `#lvlN` jumps straight to a depth.

## Earlier rounds (compressed)
- **R0-R1** skeleton (menu/select/play/win/lose, pooled particles, WebAudio, endless) then floor+wall
  texture, camera rebuild, sword-trail shader, telegraph rings, pause, combo, physical coins.
- **R2 (art)** warm/cool rig with real brazier lights, colour-grade ShaderPass (**must run BEFORE
  bloom** or the frame renders ~50% too dark), rebuilt hero and foes, contact shadows, gilded HUD.
- **R3 (content)** 12 depths, 6 biomes with their own palettes and props, 4 new foes, relic altar
  with 10 permanent relics, boss dais set piece.
- **R4 (fun)** boon draft after every depth, spike traps + lava pools, full sound design + crypt
  ambience, tighter camera, boss phase two, per-family death VFX, second wind.
- **R5 (polish)** fixed the stuck rune circle, brighter menu, iron-grate traps, de-saturated biomes,
  restyled the dash meter, legible locked cards, framed boss bar.
- **R6 (feel)** ring-discipline AI (only 1-3 foes close in, the rest orbit and take turns), hero
  rebuild v1, tighter/snappier camera, spawn waves, combat cadence.
- **R7 (art)** killed every placeholder look: the floor re-relieved, a real S-curve grade, hero
  rebuilt (capelet, crest, own key light), the 7-metre gold rune replaced by a pooled `flash()`,
  architecture pulled two stops down.
- **R8 (content)** BULWARK (frontal slashes BLOCKED, wall-bash = 1.7s stun, flank for 2.5x),
  SPLITTER (divides into two slimes on death), BONEWRIGHT (kites, raises 3 skeletons, killing it
  breaks the rite), THE GRINDER (a rolling bone mill that hurts foes too), UNLIT DEPTHS, 4 new
  depths (13-16), teaching lines for every new idea.
- **R9 (fun)** WAVES (every depth is 2-3 companies instead of one blob), score + best-per-depth,
  a real economy (par derived from the depth fought), a difficulty curve that is not flat,
  chain payouts, a wider camera, tamer bloom, lava rebuilt as magma under crust, an audio bus with
  a generated stone-chamber reverb, unlit depths that are actually unlit, a tell on the bone mill.

## Round 10 — FULL PLAYTHROUGH POLISH: the camera, the hero, the light
Shot the whole flow headlessly first (menu, select, depths 1/3/16, endless card, win, lose, altar)
using the in-page autopilot. `DBG.st()` now returns a string and `DBG.auto(on,level)` exists so
`shot.mjs` can drive a whole depth end-to-end — that is how every number below was measured.

### The 10 worst problems I saw
1. **THE HERO WAS A FLAT RED DISC.** Three rounds of "hero rebuild" had all failed for the same
   reason: everything on top of him was oxblood cloth, and from the play camera the top is all you
   see. He had no head read, no shoulders, no facing. This was the single worst thing in the game.
2. **THE CAMERA WAS 52 DEGREES DOWN AND THE GAME LOST ITS THIRD DIMENSION.** R9 raised the pitch to
   keep a far pack in frame; the price was that every character became a disc, the pillars became
   grey lozenges and the top 40% of the frame was back wall.
3. **THE FLOOR HAD TWO COMPETING HUES.** The 0.30 blue fill plus one hard sun shadow split the arena
   into a warm half and a saturated violet half with no value ramp between them.
4. **THE UNLIT DEPTH WAS BROKEN GEOMETRY.** "Unlit" was implemented as "ambient off", so every
   rubble heap, skull and crystal became a pure black cut-out scattered over a GLOWING MAGENTA
   floor. It read as a rendering bug, not as a dark room.
5. **THE DASH AFTERIMAGES LEFT DIRT ON THE LENS.** Fat additive cyan capsules that GREW as they
   faded, so a few seconds of dashing left six pale blue smears lying on the floor.
6. **DEPTH 1 WAS OVER IN 7.9 SECONDS** (bot) / ~40s (human) for 8 slimes. No arc, nothing to learn.
7. **THE SCORE WAS 67% A FLAT LUMP.** +600 for a no-hit clear dominated everything; killing things
   barely scored, so a careful player outscored a bold one and the chain meant nothing.
8. **THE CHAIN PLAQUE SAT AT `left:24px;top:29%`** — half clipped by the frame edge and drawn over
   the masonry, far from the fight it was rewarding.
9. **THE LOCKED BADGE SAT ON TOP OF THE BEST-SCORE NUMBERS** on 15 of 17 level cards ("◈98LOCKED").
10. **AFTER A WIN THE PANEL SAID THE RUN WAS OVER.** RETRY was the bright gold button; the only way
    forward (a boon card) was labelled as a reward rather than as "descend".
    (Also fixed in passing: the title screen opened on the knight's BACK — `rotation.y=menuAng+PI`.)

### What I changed
- **CAMERA — the big one.** Pitch 52 deg -> **44 deg** (`camDir 0,0.79,0.86`), base distance 11.2 ->
  10.4, aim point pulled back so the hero sits low and the arena fills the frame. Bodies, blades,
  bone and pillars have volume again and the knight is twice as big on screen.
- **HERO REBUILD, designed against a written silhouette test.** Three rules: (1) VALUE — the top of
  the hero is bright pale steel, so he is the brightest thing on a dark warm floor; (2) SHAPE —
  nothing round on top: two hard angular pauldron wedges, a dark gorget they sit against, gold
  leading edges, two small horns; (3) COLOUR — oxblood is only the cape, and the cape is the DARKEST
  thing he owns and hangs BEHIND him. Forward-leaning crest wedge + gold chest chevron so facing is
  readable at 90px. Steel pulled back one stop (0x8d9cb6) and his key light to 1.9 so he does not
  blow out to a white sheet.
- **LIGHT.** Cool fill 0.30 -> 0.15 (a rim, not a wash); hemisphere warmed and lifted to 0.70 so the
  shadow side reads as cool stone in shade instead of violet. Unlit depths get a real moonshaft
  (cold hemi 0.34, cool fill 0.20, fog 12/34) AND a drained floor (biome tint lerped 86% to grey,
  value 0.40 -> 0.24) so it is dark stone, not a magenta slab. The menu now forces `DARK=false` —
  it used to inherit the unlit palette after depth 16.
- **AFTERIMAGES** are thin (0.26 vs 0.34 radius), cool, 0.18s instead of 0.28s, and never grow.
- **LENGTH.** Every depth is 3 waves; depths 1-2 carry a 3.1x roster and the rest 2.15+idx*0.055,
  cap 26. Depth 1 is now 12 foes over 3 waves (bot 11.5s, was 7.9s).
- **SCORE.** Kills are worth 2x and the chain multiplier climbs to 4.0x at 0.13/link; the no-hit
  bonus is a **x1.55 multiplier** instead of a flat +600. Depth 1 flawless is 678 with the fight
  contributing ~440 of it.
- **HUD.** Chain plaque moved to bottom-centre above the legend (was clipped off the left edge);
  LOCKED became a top-right corner tag so the info row is readable again; the win panel labels the
  boons "CHOOSE A BOON TO DESCEND INTO DEPTH N ->" and demotes RETRY to a ghost button.
- **BONE GALLERY DRESSING** dropped two values (0xa89c82 -> 0x6d6353, 10 piles -> 6) — the skull
  piles were the same value as the skeletons, so the room looked full of enemies that were not there.

Verified headlessly: menu, select, relic altar, depths 1 / 3 / 16, endless card, win, lose.
**Zero console errors. 60 fps throughout** (the 39-47 fps readings are the first frame after page
load only).

## What is still weak (honest, for round 11)
- **THE CAMERA STILL FAILS IN THE FAR CORNERS.** Walk the hero into the far-left wall and the frame
  clamps, the hero ends up near the top-left of the frame, and a dark foreground column eats the
  bottom-left quadrant. The clamp keeps us off the void but it does not keep the FIGHT centred.
  Needs a smarter clamp (orbit the lens around the hero rather than sliding the aim point).
- **THE FOES LEAVE THE FRAME.** Pack-widening (`camFocus.e`) is driven by the AVERAGE foe position,
  which is diluted by a pack hugging one wall — two slimes were half off the right edge at depth 1.
  Drive the widening off the farthest foe, not the average.
- **THE HIT FLASH STILL BLOOMS TO A WHITE STAR** over the action in dark depths (depth 16, wraith /
  bulwark hits). Bloom 0.34/0.95 plus the pooled flash plus additive sparks is still too much at the
  exact pixel you need to read.
- **THE FLOOR STILL WASHES TO ONE HUE** in the ember and void biomes; I cut the cool fill in half but
  the fire light is still the only value structure in those rooms.
- **Waves still all spawn from the far half.** No pincer, no corridor push, no wave that arrives
  around you.
- **Depth 1-2 have no scripted beat.** More foes is not the same as an opening: a narrow corridor or
  a single elite would teach better than 12 slimes.
- **The hero's face/visor never reads** at play scale — the helm is a dark socket. A cyan eye-slit
  that stays lit would give him a face.
- **No touch/gamepad support, no difficulty options.**
- **Nobody has played 16 depths in a row.** Every length number here is still a bot's floor.
