# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
Fly eleven paper-cut canyons: thread the stone, ride the thermals, scoop embers, fly the golden
gates, dodge windmills / fire vents / hunting wisps, light the beacon. 3 stars + a letter rank and
a best score per canyon, 4 balloon skins in localStorage. `#all` unlocks everything, `#lvN` jumps to
a canyon, `#autoN` runs the dev autopilot (it prints WIN/LOSE).

## Round 1 — the game was unplayable; it became a real game
Flight model rewritten (ramped thrust, heat gauge, auto-lift after a crash, launch grace), camera
rewritten, warning language (floor glow + PULL UP + beeps), levels rebuilt and verified winnable,
first art pass, juice (shockwave rings, envelope shards, hit-stop, ember combo, win sequence),
fuller HUD, skin selector, menus over a live attract camera.

## Round 2 — art direction pass
Rock system rewritten (hash-jittered tapered columns + stratified sandstone texture), valley floor
aerial perspective, cloud ceiling rebuilt, mid-air clouds to billboards, thermals given a shaft
texture, balloon 1.25x, foreground re-cut, HUD hierarchy.

## Round 3 — new content
Four new hazard systems (fire geysers, windmills, golden gates, hunting wisps), three new canyons
(now 11), camera re-fit, pause menu, respawn helpers that avoid the new hazards.

## Round 4 (this round) — DENSITY, A REAL CANYON, SCORE AND SOUND

### The 10 worst things I saw (start of the round, all from playing it)
1. **One obstacle every 4-6 seconds.** The corridor was empty sky for most of every run. This was
   the single biggest reason the game did not feel like a game.
2. **There was no canyon.** Open air over a farm field; nothing framed the flight lane, so the shot
   had no depth and no place.
3. **The valley floor was a bright green patchwork quilt** — farmland, with visible tile seams.
4. **The cloud deck was a repeating scalloped "lace" strip** pinned across the top of every shot.
5. **The collectibles were decoration.** Embers floated wherever, off the racing line.
6. **Sound was static**: a fixed wind bed that ignored speed, no music at all, no way to mute.
7. **No score, no rank.** A 3-star run and a sloppy one looked identical; nothing to beat.
8. **Night sky banded** into visible scanlines (round 3 note, still true).
9. **Fire fields had 7 vents at 51-unit spacing** — the notes said it was unfair and it was.
10. **The stone was one fixed colour** (salmon in the warm/amber themes) whatever the sky was.

### What changed
- **The course generator is a beat system.** Twelve beat types (`beat.arch/spire/shelf/boulder/
  lift/sink/storm/mill/vent/wisp/gate/twins`), one per STEP units — 13-30 units, i.e. an idea every
  1.5-2.5 s, and every level's `k` (0..1) ramps the gap width, rock size and wind strength. Each
  canyon has a MIX list so it teaches one idea and then remixes it; later canyons include the
  hazards from all earlier ones. **Every beat drops its ember on the safe line**, so following the
  collectibles IS the correct flight line. The ember goal is now derived from the layout
  (`need = 78% of what the canyon offered`) instead of a hand-typed number.
- **The canyon exists**: two parallax rock walls (`wallTexture`) — a hazed far range closing the
  valley and a dark near wall in shadow, so the sky, the stone and the embers read against it.
- **Valley floor rewritten** as dry ochre terraces with a riverbed, scree and dead scrub.
- **Cloud deck rebuilt** as three ragged rows of big billows with real holes in it.
- **Score, rank and best score.** Embers 90+35/combo, near misses 30, gates 220, then a beacon
  bonus of 600 + 180/heart + 22/s of par beaten. Ranks D-C-B-A-S against a per-canyon target, best
  score per canyon in localStorage, shown in a HUD chip and on the end panel.
- **Sound**: wind gain now tracks climb rate + speed + the pull-up warning, a 16-step pentatonic
  drone/pad bed plays while you fly and rises with danger, **M** mutes.
- **Sky banding fixed** (1024px gradient, 7 stops, ordered dither noise).
- Fire fields now carry 2-3 vents instead of 7 (the beat system does it automatically).

### Verified this round
`#auto7` (EMBER WINDS) **WIN 41.7 s**, 6/12 embers, 3/3 gates, score 2731, rank B.
`#auto11` (WISP MOON) reaches the beacon at 44.9 s with 3 hearts, 9/15 embers, 4/5 gates.
Levels 1, 3, 5, 6, 9, 10 all played with zero console errors.

### Still weak (start the next round here)
- **The near canyon wall is too smooth** — the ridge is rolling dunes, not eroded mesa. It also
  washes out to a pale cream in the dawn/warm themes because the strata overlays are too light.
  Make it darker, jagged, and give it a few foreground buttes.
- **The old per-level layout code is still in the file**, gated behind `if(false&&idx===N)`.
  Delete it; it is ~145 lines of dead weight.
- **No endless / bonus mode.** Score and rank exist but a finished canyon still has no reason to
  replay beyond the best score. A procedural endless flight (distance = score) is the missing loop.
- **The balloon model is still a sphere + cylinder basket** with a single-cone flame.
- **Death feedback is thin**: the crash tells you nothing about what hit you (vent? blade? wisp?).
- **Trees are still bright green farm trees** in a now-rocky valley; they should be scrub/palms.
- **No geyser roar or wisp hum** — the wind and the music bed arrived, the hazard voices did not.
- The camera still shows ~35% empty sky above the flight lane in the early canyons.
