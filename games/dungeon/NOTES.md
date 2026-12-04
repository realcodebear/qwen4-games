# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash in a wide arc, Shift/RMB dash-roll with i-frames. Clear the room -> portal opens -> ride it down.
**12 hand-built depths** (slime -> bat -> skeleton -> archer -> Slime King -> knight -> hexers -> bloats
-> wraiths -> swarm -> ash legion -> Bone Colossus) then Endless Depths. 6 biome palettes, a relic altar
powered by plundered gold, stars (0 hits=3), localStorage. `#all` unlocks everything.

## Earlier rounds (summary)
- R0: skeleton (menu/select/play/win/lose), pooled VFX, WebAudio, endless, debug hooks.
- R1: rewrote floor/wall texture + fake AO, rebuilt the camera, sword-trail shader, telegraph rings,
  pause/blur handling, level select, combo, physical coins, per-level disposal.
- R2 (art pass): warm/cool lighting rig with real brazier lights + floor light pools, colour-grade
  ShaderPass (**must run BEFORE bloom** — after it, the frame renders ~50% too dark), rebuilt hero and
  enemies, contact shadows, real braziers, room architecture, dimmer telegraphs/bloom, gilded HUD.

## Round 3 — NEW CONTENT. The 10 worst things and what I did
Shot 20+ screens (menu, select, altar, depths 1/2/3/5/7/8/9/11/12, win) and judged them harshly.
1. **The camera cropped the arena.** In boss rooms you could not see the far wall, the arch or the
   portal, and foes spawned off-screen. -> Camera distance now scales with the room
   (`16.4 + (hx-11)*0.62 + (hz-8)*0.95`) and the look-ahead grew; the whole arena, including the arch,
   is in frame on every depth. Verified on depths 5, 8 and 12.
2. **Every depth was the same crypt repainted** (the #1 complaint carried from R2). -> Added a **biome
   system**: 6 palettes (Torch Crypt, Rime Vault, Bone Reliquary, Ember Foundry, Mossgrave, Void
   Sanctum) that drive floor/wall texture colours, hemisphere + key light, fog, sky, brazier fire,
   crystal and banner colours, and a **prop set**: ice spires, skull piles + rib arches, lava seams with
   obsidian teeth and ember vents, glowing mushrooms + grass tufts, untollable candles + floating orbs.
   Every depth now looks like a different place; the level-select cards print the biome name.
3. **Only 8 depths, then a repeatable endless.** -> Grew to **12 depths** with a real curve, then endless
   past 12. Endless mixes now include every new foe and can spawn a Colossus every 4th depth.
4. **The roster was 7 foes and half of them were blobs.** -> Added 4 new enemies with their own AI,
   models and telegraphs: **Hexer** (strafes, blinks away, fans 3 glowing hexes — dodge sideways),
   **Grave Bloat** (walks in, fuse ring, detonates; *killing it still sets it off*, and the blast hurts
   other foes so positioning matters), **Wraith** (fades out, reappears at your back with a landing
   ring, then claws), and the **Bone Colossus** boss (bone nova x2, raises the dead, sweeping charge).
5. **Gold had no purpose** — it was only a score. -> Added a **Relic Altar**: plunder (all of it on a
   win, half on a death) buys 10 permanent relics with levels — max heart, speed, dash cd, slash arc,
   reach, lifesteal hearts, magnet, mercy after a hit, thorns shockwave, gold bonus. Owned relics show
   in a HUD chip; the win panel tells you to spend it; Esc/menu/back all wired.
6. **The room centre was empty and boss fights had no set piece.** -> Boss rooms now get a cracked
   dais with a rune circle and two broken sentinel statues; biome props are pushed to the walls so the
   middle stays readable (the bone-biome skull confetti was reading as extra enemies — cut and darkened).
7. **Frost/void/moss biomes came out monochrome and flat** (a single hue everywhere). -> Kept the R2
   rule: every biome keeps a **warm brazier fire** against its cold ambience, and the light palettes
   were darkened/desaturated so the floor is not one flat value.
8. **The bottom of the frame was a black void strip** once the camera pulled back. -> The near wall and
   near shell were raised into a low stone parapet, so the frame ends on architecture, not on nothing.
9. **Boss bar sat on top of the arena** and the dash bar was under the control hints. -> Boss bar moved
   up under the objective bar and widened; the dash meter moved to the bottom-left corner.
10. **The level select could not show 13 depths** (cards ran off screen, endless still said
    "unlocks after depth 8"). -> 5-column grid, compact cards, biome tag, correct unlock text, and a
    relic-altar button with the wallet on it. Hex bolts became glowing orbs (cones read as paper
    triangles), the hex cadence was capped (max 5 live) and bloat fuses are capped at 2 at once so the
    floor never turns into unreadable red noise.

## What is still weak (honest, for round 4)
- **No sound design pass at all**: no crypt ambience/drone, no music, and every sfx is still untested
  by ear. The new foes reuse old sfx.
- **Balance is still guesswork.** The Colossus has 38 hp and three attacks with no playtest; bloats and
  wraiths may be too punishing together at depth 11. No difficulty options.
- **Relics are a flat shop.** No run-defining choices, no synergy, no way to respec, and the altar is
  only reachable between depths — you never see a relic *do* anything dramatic on screen.
- **The new foes have no death VFX of their own**: the wraith should dissolve into mist, the bloat
  should leave a scorch + viscera, the hexer should pop into runes. They all use the generic burst.
- **No hazard terrain** yet: no spike pits, no crumbling floor, no lava pools that burn. Biomes are
  still purely cosmetic.
- **Boss variety is thin**: three bosses, all "big thing with a ring telegraph". No phases, no adds
  with health bars of their own, no enrage.
- **Perf unverified headless** (bloom + shadows + more point lights + more props). Real-GPU frame time
  is assumed, not measured.
- The Bone Colossus still reads as a pale stick figure from directly above; it wants a wider shoulder
  silhouette and a ground-hugging shadow.
- No touch/gamepad controls; endless has no record screen; the hero's crest is still small from above.
