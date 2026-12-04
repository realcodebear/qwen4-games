# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, ESC/P = pause. Fly eleven paper-cut
canyons, scoop embers, fly the golden gates, dodge stone / windmills / fire vents / wisps,
light the beacon. 3 stars per canyon, best times + 4 balloon skins in localStorage.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot
(it prints WIN/LOSE — use it to re-check solvability).

## Round 1 — the game was unplayable; it became a real game
Flight model rewritten (ramped thrust, heat gauge, auto-lift after a crash, launch grace),
camera rewritten (corridor fit, lookahead, roll, shake, fov punch), warning language
(floor glow + PULL UP + beeps), levels rebuilt on a lattice and verified winnable, first art
pass, juice (shockwave rings, envelope shards, hit-stop, ember combo, win sequence), fuller HUD,
skin selector, menus over a live attract camera.

## Round 2 — art direction pass
Rock system rewritten (hash-jittered tapered columns + stratified sandstone texture with
correct planar UVs), valley floor given aerial perspective, the 2200 grass "pins" deleted,
cloud ceiling rebuilt as a soft deck, mid-air clouds to billboards, thermals given a shaft
texture + drifting motes, balloon 1.25x, foreground re-cut, HUD hierarchy.

## Round 3 (this round) — NEW CONTENT: four new hazards, three new canyons, a pause menu

### The 10 worst things I saw (start of the round)
1. **Only 8 canyons and 3 hazard families.** After level 4 every canyon was arches + bobbing
   rocks + wind columns. Nothing new in 30 runs.
2. **The camera left ~40% of the frame as empty sky** with the balloon pinned to the bottom,
   so the shot looked empty and the player could not read what was coming.
3. **No pause.** ESC dumped the run straight to the menu — the notes said so and it was still true.
4. **The ground was pure decoration** (round-2 note) and still is.
5. **The collectible was only one type** (the ember diamond); there was no route choice.
6. **Nothing in the air ever moved toward you** — every hazard was static or bobbing.
7. **The windmill/mill idea had no visual language** anywhere: the ceiling was just a lip.
8. **The geyser smoke I first wrote rendered as black specks** across a bright sky.
9. **Level bodies were indexed by the wrong numbers** — my first pass put the mills into
   FIRE FIELDS and left THE MILLS empty (found by playing it, not by reading it).
10. **The gate glow was so bright it swallowed the ring and the ember inside it.**

### What changed
- **FOUR new hazard systems**, all built in code, all pooled/instanced, all in `hazardTick()`:
  - **Fire geysers** — a scorched mound in the valley floor, 1.5 s of swelling warning glow,
    then a 0.9 s fire column (new `fireTexture`, additive, anchored at the vent) with a point
    light, rising embers and warm smoke. Lethal in the core, so you time them.
  - **Windmills** — hang from the cloud deck on a stone mast (the mast is a real collision
    box, so the stone mesh draws it too), with 2-3 rotating blades and gold tip lamps.
    The blade sweep is guaranteed to leave a >=11 unit lane underneath.
  - **Golden gates (hoops)** — fly through one for +50% burner heat, a gold burst, a ring and
    a "GATE +HEAT" pop. New HUD chip `◎ n/N`, shown on the end panel. They are the route
    reward: several sit in the safe lane under a mill, with an ember inside.
  - **Wisps** — lantern spirits that patrol on a sine and slowly *hunt your altitude*
    (0.7 u/s within 34 units). The only hazard that moves toward you.
- **Three new canyons** (now 11): **9 THE MILLS** (windmills + gates), **10 FIRE FIELDS**
  (7 vents on a 3.9 s beat + an updraft to escape the fire zone), **11 WISP MOON**
  (wisps + mills + vents + a needle tunnel). Canyons 7 and 8 each teach one late hazard.
- **Camera**: the fit margin dropped 6.4 → 4.2 and the camera now rides with the balloon
  (`P.y*0.72 + ceiling*0.20`), so the frame is flight instead of half empty sky.
- **Pause menu** (ESC or P): stats + RESUME / RESTART / MENU; the game also pauses on blur.
  Respawn helpers (`clearOf`) now refuse spots near a mill, a vent or a wisp.
- **Dev autopilot** learned the new hazards (blade discs are solid to it, wisps are avoided,
  it never parks low over a vent, and it steers toward the next gate) so `#autoN` still proves
  the canyons are flyable.

### Verified this round
`#auto9` (THE MILLS) **WIN 43.6 s** with 3 hearts. `#auto11` (WISP MOON) reaches the beacon
with 10/12 embers and 2/2 gates. All 11 levels build with zero console errors.

### Still weak (start the next round here)
- **FIRE FIELDS is still too hard** — the autopilot dies around 70% with 0 hearts. The vents
  are fair in theory (long warning, narrow core) but 7 of them at 51-unit spacing plus boulders
  is a lot. Next round: fewer vents, or make an eruption *lift* you instead of only killing.
- **The cloud deck is still a repeating scalloped "lace" strip** across the top of every shot.
  It is the single worst object in the game now.
- **The night sky has visible horizontal banding** (scanlines) in the `night` theme.
- **The valley floor is a patchwork quilt** of hard green/yellow rectangles; still decorative,
  still nothing you can land on or touch.
- **The stone is still salmon in the `warm`/`amber` themes** (unchanged since round 2).
- **No second mode.** An endless/procedural run, or a gate-only bonus run, would give the
  "one more try" loop more teeth than another linear canyon.
- **The balloon model is unchanged**: smooth sphere + cylinder basket, single-cone flame.
- **Sound is thin**: no wind that responds to speed, no geyser roar, no wisp hum, no music.
- **The menu card still covers the balloon**; the attract camera never shows a new hazard.
