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
  lighting de-washed, tighter camera clamp, boss phase two, per-family death VFX, second wind,
  status visuals, win panel became the reward screen.

## Round 5 — FULL PLAYTHROUGH POLISH. The 10 worst things, and what I did
Shot the whole flow (menu -> select -> play -> portal -> win panel -> lose panel -> pause -> altar ->
depths 1/5/8/10/12) and judged every PNG hard.
1. **A giant cyan rune circle was stuck in the middle of every room.** `groundMark()` set `o.r` but never
   applied it as a scale, so a recycled mark kept the scale of whatever enemy telegraph used that slot
   last. One-line fix (`o.m.scale.setScalar(r)` + opacity reset). This was the single ugliest bug.
2. **The menu was 80% black** and the hero was a speck behind a wall of text. -> Light top-heavy scrim,
   brighter menu light rig (torch 6->9.5, braziers 13/12->22/20, hemi 0.62->0.95), camera pulled in to
   R13.8/y9.4, hero scaled to 2.0 and turned to face the lens, buttons moved to the foot of the screen so
   the middle stays clear, and the how-to is now a row of key chips + one goal line.
3. **The camera was framed on the room, not the fight.** A third of the frame was bare floor and a pack
   camping the far wall was cut off the top. -> dist 14.2 -> 11.4, clamp tightened, plus a new focus
   system: the lens drifts toward the pack centroid, widens with the farthest foe, and a hard rule keeps
   the hero between 40% and 82% down the frame. When the portal opens it leans toward the portal.
4. **The exit was invisible.** The portal was a 2-unit ring tucked under the far wall behind the HUD. ->
   It is now a landmark: a light column + core beam, a floor glow, a pulsing halo, a brighter light, plus
   a DOM **waypip** that tracks it on screen and pins to the frame edge when off-view.
5. **Spike traps read as holes punched in the floor** (flat near-black disc). -> Rebuilt as a raised iron
   grate: canvas-textured slotted plate, a bevelled metal rim, and seven spike tips that idle proud of the
   plate so you can see what it is before it fires.
6. **Every biome was one flat saturated hue** (depth 8 an unbroken indigo slab, depth 5 a sheet of neon
   green). -> Floor and wall tint lerped 38% toward neutral stone; Mossgrave's 18 emissive mushroom caps +
   24 additive green pools cut to 11 caps and 2 soft pools; the centre sigil dimmed to 0.085 and warmed.
7. **The dash meter was a bare blue rectangle** floating in the bottom-left corner, unstyled and
   disconnected. -> It is now a chip in the top-left plaque row: label + a rounded inset track.
8. **Transient DOM effects froze on screen.** The combo plaque and floating numbers stayed on top of the
   win/lose panels. -> `setMode()` now kills the combo, all floats, the waypip and the damage flash. The
   combo plaque is also smaller and sits higher.
9. **Locked depths were unreadable** (opacity .66 + grayscale + brightness .8 on an already dark card) and
   relic cards had ragged heights with no affordability cue. -> Locked cards stay legible with muted type
   and an explicit LOCKED badge; relic cards get a fixed min-height, ellipsised titles and a dimmed cost.
10. **The boss bar was a bare orange stripe jammed under the objective chip.** -> Its own framed plaque
    with notches, a glow, and a PHASE TWO marker that appears when the boss flips.
    Also: kill decals were man-sized pale mint ellipses — now small dark damp stains.

## What is still weak (honest, for round 6)
- **The hero model is the weakest asset in the game.** From the play camera he reads as a blue cone with
  a red crest; the cape, pauldrons and face never resolve. He needs a real rebuild (head, shoulders,
  readable silhouette) — this is the next big win.
- **Foes clump into one blob** at spawn because they all path straight at you with only pairwise
  separation. There is no flanking or ring formation, so fights are one lump of overlapping models.
- **The boon draft is still untested in a real 12-depth run**; midas fury and glass fury are guesses.
- **Hazards are placed randomly**, not authored; five grates in a small room can block a lane.
- **No audio mixing** (no master compressor) and never heard on real speakers.
- **Perf only checked headless at ~60 fps**; no measurement on a real GPU or with 30+ foes.
- Endless still has **no record screen**; relics cannot be respec'd; no touch or gamepad controls.
- The `DBG.fps()` label prints "60ms avg" when it means 60 fps — cosmetic, but confusing.
