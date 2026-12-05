# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash, Shift/RMB dash-roll with i-frames. Clear the room -> portal opens -> ride it down.
**16 hand-built depths** + Endless, 6 biome palettes, hazard terrain, an **unlit-depth** mode,
a between-depth **boon draft**, a relic altar paid for with plunder, stars, localStorage. `#all` = all
unlocked, `#lvlN` jumps straight to a depth.

## Earlier rounds (compressed)
- **R0** skeleton: menu / level select / play / win / lose, pooled particles, WebAudio, endless, debug hooks.
- **R1** floor+wall texture and fake AO, camera rebuild, sword-trail shader, telegraph rings, pause, combo,
  physical coins, per-level disposal.
- **R2 (art)** warm/cool rig with real brazier lights, colour-grade ShaderPass (**must run BEFORE bloom**
  or the frame renders ~50% too dark), rebuilt hero and foes, contact shadows, gilded HUD.
- **R3 (content)** 12 depths, 6 biomes with their own palettes and prop sets, 4 new foes, relic altar with
  10 permanent relics, boss dais set piece, camera re-fit.
- **R4 (fun)** boon draft after every depth, spike traps + lava pools, full sound design + crypt ambience,
  lighting de-washed, tighter camera clamp, boss phase two, per-family death VFX, second wind.
- **R5 (polish)** fixed the stuck rune circle, brightened the menu, re-framed the camera, iron-grate spike
  traps, de-saturated biomes, restyled the dash meter, legible locked cards, framed boss bar.
- **R6 (feel)** ring-discipline AI (only 1-3 foes close in, the rest orbit and take turns), hero rebuild v1,
  menu diorama without pillars, tighter/snappier camera, noise reduced, spawn waves, combat cadence.
- **R7 (art)** killed every placeholder look: floor pools cut and the slabs re-relieved, the grade shader
  given a real S-curve + black crush, hero rebuilt (capelet, crest, own key light), the 7-metre gold kill
  rune replaced by a pooled light `flash()`, the aim wedge turned into a small sheen, architecture pulled
  two stops down, rubble/crystals/slimes de-toyed, the neon floor sigils replaced by worn inlays.

## Round 8 — CONTENT: three new families, a new hazard, a new mode, four new depths
Shot the whole flow again (menu, select, depths 1/13/14/15/16, endless, win). Then built content.

### The 10 problems I saw
1. **The crypt had one idea repeated 12 times** — every foe either walked at you, dove at you or shot
   you. Nothing made you change how you fought.
2. **No foe could not be face-tanked.** The knight charges but you can just stand and swing.
3. **Killing a foe always ended it.** There was no reason to keep swinging at a wounded thing.
4. **Hazards were floor plates you stand on.** Nothing moved in the arena; the room was furniture.
5. **Depth 12 was the end of the game** — the last third of the curve was just "more endless".
6. **Every depth was lit exactly the same**; only the palette changed (flagged since R7, never fixed).
7. **The gold rune ring under the hero** was still a big debug circle in every frame (R7 toned the
   others down and left this one at 0.5 + a per-frame override to 0.32).
8. **The hero's pauldrons were two blue balls** — from the play camera he still read as a toy.
9. **The level select broke at 17 cards**: LOCKED badges sat on top of "DEPTH 14/15" and the
   altar/back buttons were pushed off the bottom of a 720px screen.
10. **Nothing taught the new things** — a new foe arriving with no line of text is just a bug.

### What I changed
- **BULWARK** (`ETYPES.bulwark`, depth 14, endless mixes): an iron wall on legs with a curved slab
  tower shield, rivets, a lit helm slit and a rusted crest. Frontal slashes are **BLOCKED** — sparks on
  the shield, a clang, "BLOCKED" float text and the player is pushed back off it. It bashes on a
  telegraph; if the bash hits a wall it is **stunned for 1.7s**, the shield drops to the floor, a star
  crown spins over it, and slashes then do **2.5x**. Flank it any time (facing dot < 0.30 = clean hit).
- **SPLITTER** (`depth 13`): a lumpy gelatinous ooze with a visible seed. On death it bursts and
  **spawns two slimes** ("SPLIT!" float), each counted into `LV.total` so the portal waits for them.
- **BONEWRIGHT / necro** (`depth 15`): a robed summoner with a floating skull staff and a spinning rune
  ring. It never closes, kites, blinks away if you reach it, and **raises 3 skeletons every 5.4s**
  (capped at 13 foes). Killing it **breaks the rite**: every risen skeleton crumbles in a staggered
  wave. It is a priority target, not a damage sponge.
- **THE GRINDER — rolling bone mill** (`addRoller`, depths 16 + endless): a spiked skull ball that rolls
  the length of the room, **bounces off walls and pillars**, kicks up dust and sparks, and **damages
  foes as well as you** (so you bait it into packs). Depth 16 runs two.
- **UNLIT DEPTHS** (`dark:1`): the braziers go cold (0.10), hemi/sun drop, fog closes to 13/34, the
  torch flames shrink and the knight's own lantern nearly doubles. Same foes, completely different fight.
- **4 new depths (13-16)** each built on one new idea: Ooze Well / Iron Vigil / Chapel of the Bonewright /
  The Grinding Dark. Endless moved to card 17 and its rotation now includes bulwarks, splitters,
  necros and mills (`roll` is stripped out of the enemy map so it can never be spawned as a foe).
- **Teaching lines**: every new idea gets one hint 3s into its depth (shields, dividing ooze,
  bone-wright, mills, unlit).
- Fixes 7/8/9 above: hero ring 0.5 -> 0.15 (and the per-frame override with it), pauldrons rebuilt as
  flat dark-steel plates with a gilded lip, level-select grid tightened to fit 17 cards with the LOCKED
  badge moved to the bottom-right corner.

Verified with headless screenshots: menu, select (17 cards), depths 1/13/14/15/16, endless 1,
stunned bulwark, splitting ooze, portal, win panel + boon draft. **Zero console errors.**

## What is still weak (honest, for round 9)
- **The hero is still the weakest art in the game.** The pauldrons are better but he is still a
  blue-and-red cone from the play camera. He needs a real cloak mesh and a helm with a brow ridge;
  the crest should be shorter so the helm reads.
- **Skeletons and archers are near-white** and blow out against the dark floor in the moss/void
  biomes — they want the same two-stop darken the architecture got in R7.
- **The mill has no tell.** It is fast and hurts, but there is no warning line before it arrives; a
  floor groove or a dust plume showing its lane would make it fair instead of merely deadly.
- **Only one dark depth.** The unlit mode is the most interesting new thing and it is used once;
  it should be a modifier on 2-3 later depths, or its own endless variant.
- **The bulwark's block is silent to a new player until it happens.** A shield-glint when it raises
  into guard, and a distinct guard stance, would sell it before the first BLOCKED.
- **No new boons/relics for the new foes** — e.g. a relic that breaks shields, or a boon that makes
  your slash shove the mill off course.
- Still no audio mixing/compressor, no gamepad/touch, and no full 16-depth run has been played
  through in one sitting (levels 13-16 were only tested with the debug warp + god mode).
