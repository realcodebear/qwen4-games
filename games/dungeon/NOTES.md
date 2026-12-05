# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash, Shift/RMB dash-roll with i-frames. Clear the room -> portal opens -> ride it down.
12 hand-built depths (slime -> bat -> skeleton -> archer -> Slime King -> knight -> hexers -> bloats
-> wraiths -> swarm -> ash legion -> Bone Colossus) then Endless. 6 biome palettes, hazard terrain,
a between-depth **boon draft**, a relic altar paid for with plunder, stars, localStorage. `#all` = all unlocked.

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

## Round 7 — ART DIRECTION: killing every "placeholder" look
Shot the whole flow (menu, select, depths 1/5/9, slash, dash, pause, win) and judged each PNG hard.
The 10 problems and what I did:

1. **The floor was a flat salmon/pink wash** — two fat additive `pool()` discs per brazier (4.6u @ 0.44)
   overlapped over the whole arena, on top of a low-contrast texture and 1.34 exposure. -> Pools cut to
   2.7u @ 0.26 + 1.15u @ 0.20, floor slab count up (repeat 2.2 -> 1.55), base value 0.66 -> 0.40,
   texture variance 22 -> 38, bump 1.4 -> 2.6. The slabs now have real relief and grout.
2. **Everything was mid-grey with no blacks** — the crypt had no depth. -> Grade shader rewritten: a
   tonemap knee, saturation, colder shadows, warmer highlights and a `pow(c,1.22)` black crush;
   exposure 1.34 -> 1.22, hemi 0.62 -> 0.46, sun 1.05 -> 1.35. Torch pools are now the only bright thing.
3. **The hero read as a blue barrel / snowman.** -> Rebuilt again for the 3/4 camera: dark-steel plate
   with lighter trim, a wide shoulder mantle, big flattened pauldrons, a **crimson capelet** (so he is
   steel+gold+oxblood from every angle), a tasset skirt, a taller oxblood crest fin, and a **cape that
   swings** with the run cycle. He also carries his own key light (2.6) plus a cold rim light — before
   that he sank into the floor.
4. **Kills stamped a 7-metre gold rune circle** (`groundMark(...,contactR*7,0xffd070)`) — the single most
   debug-looking thing in the game. -> New pooled `flash()` (soft radial light burst) replaces every
   impact/kill/thorn/second-wind stamp; rune marks are left only for enemy telegraphs.
5. **The aim indicator was thin gold concentric arcs over the whole floor.** -> Gone as a floor decal:
   the wedge is now a 2.6u warm sheen at 0.085 opacity that only appears when a foe is in the arc.
6. **The cursor was a white blob** (glow sprite at the mouse). -> A small cold ring that rotates, at
   0.30/0.10 opacity.
7. **The sword trail drew as two thin outline arcs.** -> Shader rewritten to a filled crescent
   (hilt-to-tip body + hot leading lip), cool moonlight blue, 26 segments, tilted, dimmer (uOp 0.40).
8. **Architecture was the brightest thing in frame** (pale grey pillars, black-stick sconces, a pure
   black rectangle for the doorway). -> All stone pulled down ~2 stops with texture+bump, pillars
   re-textured dark, braziers gained a flickering additive halo **sprite** (pooled in `torchGlows`),
   the arch is a depth-graded shaft texture now.
9. **Rubble read as floating pale-grey debug spheres** and the corner crystals as cyan paper cut-outs.
   -> Rubble darkened, flattened (scale.y 0.62), cleared out of the middle 62% of the arena; crystals
   are dark mineral with an emissive heart, a rock bed and a halo sprite.
10. **The floor sigil and the boss dais were giant neon geometric decals.** -> Centre sigil replaced by
    a worn mosaic inlay (`inlayTex`, dark, non-additive, chipped); the boss dais rune is an inlay too and
    its ring went 0.16 -> 0.06. Also: slimes got small amber eyes set into the gel + a dark sediment base
    (googly whites read as toys), and the "MIDSAS FURY" typo is fixed.

Verified with 16 headless screenshots (menu, select, depths 1/5/9, slash, dash, boss, win):
**zero console errors.**

## What is still weak (honest, for round 8)
- **The hero silhouette is better but still toy-like up close.** The pauldrons are spheres, the helm is
  a ball with a fin. A real fix is a sculpted helm (brow ridge + cheek plates), a proper cloak mesh
  (a curved plane, not a cone) and a weapon that reads at 60px. The menu camera still catches him from
  behind at some orbit angles.
- **Bats and wraiths are flat.** Bats are one triangle per wing (paper planes); wraiths are two pale
  cones. They need tattered wing membranes, a body silhouette and some inner glow.
- **The Slime King is a beach ball** with a crown you cannot see from the play camera.
- **Lighting is still one rig for every biome** — only the colours change. Frost should be cold and
  high-contrast, ember should be under-lit from below, void should be near-black with emissive props.
- **No shadows land where you can read them**: the sun shadow map is soft and the floor is dark, so
  contact shadows do most of the work. A second, sharper key light per room would sell the depth.
- **The floor is busy now** — with smaller slabs the tiling repeats visibly in the wide shots.
- Still no audio mixing/compressor, no gamepad/touch, endless has no record screen, and no full
  12-depth run has been played through in one sitting.
