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
  lighting de-washed, tighter camera clamp, boss phase two, per-family death VFX, second wind, win panel
  became the reward screen.
- **R5 (polish)** fixed the stuck giant rune circle (groundMark scale bug), brightened the menu, re-framed
  the camera on the fight, made the portal a landmark with a waypip, rebuilt spike traps as iron grates,
  de-saturated every biome, restyled the dash meter, killed frozen DOM effects, legible locked cards,
  framed boss bar.

## Round 6 — GAME FEEL: bugs, controls, camera, first 10 seconds
Shot the whole flow (menu, depth 1/5/6/9 opening, slash, dash, pause, win, lose, select, #all) and
judged every PNG hard. The 10 problems and the fixes:

1. **The player got swarmed in the first 3 seconds** — every foe pathed straight at the hero into one
   overlapping blob. -> New **ring-discipline AI**: every melee foe holds a personal circle (holdR 4–5.6)
   and only AGGRO_MAX of them (1 early, 2 at 6+ foes, 3 at 11+) may close in; the rest orbit and take
   turns charging (`pressT`/`pressing`). An idle player at depth 1 now takes zero hits in the first
   seconds; packs read as "one on me, the rest flanking".
2. **The hero was a blue barrel with a candle hat.** -> Rebuilt: tapered cuirass + chest plate, gilded
   gorget and belt, spiked pauldrons, oxblood plume (non-emissive), helm with cyan eye glints. The
   torch light was moved off his skull (it was lighting the crest like a flame) and the menu torch was
   dimmed (it was blowing the sword hand into a white orb).
3. **The menu sword was a giant bloomed blue cone.** -> Slimmer 4-facet blade with a real tip cone,
   dimmer fuller, new guard-stance menu pose.
4. **A grey slab floated in the menu corner** — a pillar cap between the orbiting menu camera and the
   hero. -> Menu diorama places no pillars (`MENU_VIEW`), and in-game pillars stay out of the near half
   of the room (they also blocked the frame there).
5. **Camera was loose and laggy.** -> Base distance 11.4 -> 9.8, focus widening capped lower, follow
   lerp roughly 2x snappier. The knight now fills the frame and movement lands under the cursor.
6. **Visual noise**: centre sigil dimmed to 0.045, aim wedge opacity roughly halved, hero ring toned
   down, spawn telegraphs no longer burn for the whole wave delay (they flash and fade).
7. **Foes overlapped the player's space.** -> A soft keep-out push (6.5 u/s) for every non-lunging foe.
8. **Spike traps were manhole-sized.** -> Scaled to 0.78, damage radius 1.55 -> 1.22; they read as
   pressure plates now.
9. **Spawn pacing**: the horde used to launch at t=0. It now arrives in three waves (0 / ~1.4s / ~2.7s)
   and opening invulnerability went 1.6 -> 2.4s.
10. **Combat cadence was mushy.** -> Slash cd 0.28 -> 0.25, lunge 4.5 -> 5.8, hit-stop 0.075 -> 0.095,
    dash 0.85s cd / 21.5 u/s. Also: void-biome candles dimmed (they read as scattered white pills),
    DBG.fps label fixed ("60 fps", not "60ms avg").

Verified with 27 headless screenshots: menu, level select (#all), depths 1/4/5/6/9, slash+chain+coin
pickup, pause, win+boon draft, lose. **Zero console errors.**

## What is still weak (honest, for round 7)
- **The hero still reads as a barrel from the play camera** (top-down 3/4 hides the chest plate and
  face). The rebuild helped but the silhouette needs work — maybe a cape that swings, broader shoulders,
  or a taller helm plume that breaks the round outline.
- **Ring discipline is tuned for melee only.** Archers/hexers still clump in pairs; bats wobble in a
  line. Wraiths blink onto the player and can visually stack (semi-transparent cones overlap).
- **The aim wedge is still the loudest floor decal** — it could become a subtle blade-glint instead.
- **No audio mixing** (no master compressor); never heard on real speakers.
- **Perf only checked headless**; no measurement with 30+ foes on a real GPU.
- Endless still has **no record screen**; relics cannot be respec'd; no touch or gamepad controls.
- The boon draft has never been exercised through a full 12-depth run in one sitting.
- Slime hops still let them pass *over* the keep-out ring mid-air (their y-bounce reads as ignoring the
  push); a hop-aware separation would sell it.
