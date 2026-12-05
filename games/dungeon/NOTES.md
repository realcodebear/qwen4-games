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
- **R3 (content)** 12 depths, 6 biomes with their own palettes and prop sets, 4 new foes (hexer, grave
  bloat, wraith, Bone Colossus), relic altar with 10 permanent relics, boss dais set piece, camera
  re-fitted so every arena is in frame.

## Round 4 — FUN AND DEPTH. The 10 worst things, and what I did
Shot 25+ screens (menu, select, altar, depths 1/3/5/7/8/10/12, endless, win panel, lose panel,
corner cases) and judged them harshly.
1. **Nothing rewarded a run.** Clearing a depth gave gold and nothing else — no build, no choices.
   -> Added a **boon draft**: after every depth the win panel offers 3 of 12 boons and the run continues
   with it (cinder blade burn, gravefrost chill, thunder clap every 5th hit, glass fury +60% dmg/-1 heart,
   whirlwind full-circle slash, bloodthirst, midas fury, second wind, unreal haste, oathblade, mercy of
   stone, gravequake dash blast). Boons carry between depths and reset on a new descent or a death,
   show as glyphs in a HUD chip. This is the "one more run" hook.
2. **The crypt never fought back** — biomes were pure cosmetics, the floor was a flat safe plane.
   -> **Hazard terrain**: pooled **spike traps** (idle -> pulsing warn ring -> erupt -> retract; they hurt
   *foes too*, so you can lure a pack onto them) and **lava pools** in the Ember biome (burn the player,
   cook foes, vent embers). 0 traps under depth 3, up to 5 after, trap cadence shortens with depth.
   Placed away from spawn, portal, pillars and each other.
3. **No sound design at all.** -> Full pass: per-family death voices (squish, bone clack, rune pop, mist,
   boom), a spike *shing*, lava hiss, a deep sine **boom** for blasts, clang for shockwaves, combo-pitched
   hit/kill, a heartbeat when you are on the last heart, and a **crypt ambience** — three detuned drones
   plus filtered noise whose volume swells with the number of living foes and drops when the portal opens,
   with a slow random bell. Ambience only starts on a real click (no AudioContext before a gesture).
4. **Every biome was one flat hue** (the #1 carried complaint). -> Cut the hemisphere flood from 1.25 to
   0.62 and desaturated its colour toward neutral, dropped the cool fill/rim, darkened the floor tint to
   0.60 and the walls to 0.80, raised exposure, and made the brazier pools bigger and hotter. Colour now
   lives in the fire, the crystals and the foes instead of washing the whole room.
5. **The frame ended on black void** when you walked into a corner (the camera clamp was far too loose and
   the side walls were too short). -> Tightened the camera clamp to ±(hx-5.6), raised the side walls from
   4.6 to 7.2 so they hide the crypt exterior, pushed the foreground columns out of the frame, and
   re-fitted distance/angle so the hero reads bigger. Verified in the worst corner (depth 8, left wall).
6. **Bosses were one-note.** -> **Phase two** at half health: banner, red aura, a shockwave burst, +28%
   speed, 1.5x attack cadence and a wave of adds (slimes / bats / skeletons). Boss death banner now uses
   the right name and a fanfare.
7. **Every foe died with the same generic burst.** -> Per-family death VFX: slime goo splatter + green
   puddle decal, wraith dissolving into rising mist, bloat fireball, hexer rune pop with a rune ring,
   skeletons/bows/knights bone clatter + pale stain, bats a purple flicker, bosses a dust column + quake.
8. **Getting hit was the only consequence** and death was the end of everything. -> **Second wind** boon
   (one free death per depth, with a shockwave and a banner), mercy-of-stone boon, and the lose panel now
   tells you what to do differently. Damage, thorns and shockwaves all feed the same juice path.
9. **Statuses had no visual language.** -> Burn ticks with rising embers and orange damage, chill tints
   the foe blue and slows it 45%, lava cooks with sparks; all pooled, no per-frame allocation.
10. **The win panel was a dead end** (one NEXT button). -> It is now the reward screen: stars, gold,
    time/chain, the altar reminder and the boon draft above the buttons.

## What is still weak (honest, for round 5)
- **The boon draft is untested in a real 12-depth run.** Boons that touch enemy speed (midas) or hearts
  (glass fury) may be badly balanced; second wind and gravequake are implemented but barely exercised.
- **Hazards are placed randomly, not designed.** Five spike traps in a small room can read as noise and
  can block a lane; there is no authored layout and no difficulty toggle for them.
- **The lighting fix was verified on 4 biomes only.** Moss/void/frost may now be too dark, and the tall
  side walls are a blunt instrument — they may occlude a foe hugging the wall from some angles.
- **No audio mixing**: everything is raw gain values, there is no master compressor, and the drone plus
  the sfx can pile up. Never heard on real speakers.
- **Perf still unmeasured headless** (bloom + shadows + point lights + hazards + particles).
- Endless still has **no record screen** and no separate best-time/depth display; relics cannot be respec'd.
- No touch or gamepad controls.
- The hero still reads small from directly overhead; the crest wants to be wider.
