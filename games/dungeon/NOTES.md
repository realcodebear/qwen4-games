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

## Round 9 — FUN AND DEPTH: waves, score, a real economy, a readable arena
Shot the whole flow first (menu, select, depths 1/3/8/10/12/16, endless, win, lose) with a new
in-page autopilot (`DBG.bot(on)`) so the game could actually be played headlessly and reviewed.

### The 10 problems I saw
1. **A depth was over in FOUR SECONDS.** Depth 1 = 4 slimes, one blob, portal. There was no arc,
   no tension, nothing to get good at. This was the whole game's problem in one line.
2. **The economy was broken.** Par was a fixed 55s, so a 3.7s clear paid +102 of 108 gold. The
   time bonus WAS the loot and the Relic Altar was decoration.
3. **The difficulty curve was literally flat.** `hpMul`/`spdMul` were `1+k*0.12` where k is the
   *endless* counter — so outside endless they were exactly 1 forever. A depth-15 knight had the
   same 5 hit points as the one in depth 6.
4. **You could not see the fight.** The lens was tight enough that a pack on the far side of the
   room was not in frame, and standing in a corner swung the camera outside the crypt onto black
   void past the wall.
5. **Every kill flash clipped into a featureless white blob** over the knight (bloom 0.46 @ 0.85 +
   a 0.5-opacity pooled flash), which is exactly where you need to see what you just hit.
6. **The lava pool read as a HOLE in the floor** with a fire floating over it: a near-black disc +
   an additive orange blob.
7. **The chain did nothing.** A combo counter multiplied gold by at most 1.12x and then expired.
8. **The audio had no bus.** Every oscillator hit `a.destination` raw; a boom + kill + three hits
   in one frame clipped into a flat buzz, and the crypt had no space in it.
9. **"The Grinding Dark" was not dark.** The brazier *lights* went cold but their additive flame
   sprites did not, and the per-frame flicker re-captured the already-shrunk scale as its base.
10. **No reason to replay a cleared depth.** No score, no best, nothing on the card you chase.
    (Plus, from earlier rounds and still true: the hero is the weakest art in the game.)

### What I changed
- **WAVES — the big one.** `buildWaves()` splits a depth's roster into 2-3 companies (boss depths
  always 3), interleaved so no wave is "all archers", each heavier than the last, capped at 24
  foes per room. Clearing a wave pays plunder (`WAVE 2 OF 3` banner, gold burst, +25/40), the
  floor cracks and the next company climbs out after 1.5s. The objective bar is now per-wave and
  reads `W2/3 · CLEAVE 5 / 10`. Depth 1 is 8 foes over 2 waves; depth 16 is ~24 over 3.
- **Score, and a real economy.** `LV.score` (kill value x chain multiplier, +120+8n per chain,
  +600 flawless, wave bonus x3, speed x2, best-chain x10) with a **best score per depth** in
  localStorage, shown on the win panel, the lose panel and every level-select card. Par is now
  derived from the depth you actually fought (`16 + foes*3.4 + (waves-1)*9`) and the speed bonus is
  capped at ~3.5x the kill gold, so plunder comes from killing things again.
- **Difficulty curve.** `hpMul = 1+idx*0.085`, `spdMul = 1+min(0.34, idx*0.021)`, both multiplied
  by the endless factor. Plus a **THREAT rating** (1-5 gold pips) on every level-select card so the
  curve is legible before you commit.
- **Chain rewards.** Every 8 kills in one breath pays out: a heart if you are hurt, plunder if you
  are not, with a chime, a flash and a shake. The new ETERNAL CHAIN relic makes it every 5.
- **Camera.** Base distance 9.8 -> 11.2, elevation 0.80 -> 0.82, wider pack-tracking expansion, and
  corner clamps that keep the frame on stone instead of on the void.
- **Bloom + flashes.** 0.46/0.85 -> 0.34/0.95 and the pooled flash halved. Hits are readable now.
- **Lava rebuilt** as a bed of magma under a cracked crust (a code-drawn vein/plate texture used as
  both map and emissiveMap) ringed with broken rock, and it dims in unlit depths instead of blowing
  out as the brightest thing in the room.
- **Audio bus.** master gain -> compressor -> a code-generated stone-chamber impulse response
  (1.9s decay + early slaps) at 30% wet. Every voice and the ambience go through it. Four new
  voices: wave, chain, shieldBreak, mill, star.
- **Unlit depths really are unlit** (`torchK` scales every flame/glow sprite, no embers, fog 11/30,
  hemi 0.10, sun 0.16) and the base flame size is captured once at build time.
- **The mill has a tell.** It now charges at the wall: it stops, the sockets fire, a groove of light
  burns along the lane it is about to take, then it launches 28% faster. It is emissive so you can
  see it in the dark.
- **New answers for the R8 foes**: SUNDERING MAUL (3 frontal hits shred a bulwark guard -> GUARD
  BROKEN + stun), MILLWRIGHT CHARM (mills ignore you and crawl), ETERNAL CHAIN, and two new boons
  (EXECUTIONER, REAPERS TAKE).
- **Hero + foes toned down for the play camera**: the mantle is now a flared oxblood cone with a
  gilded rim instead of a box, the pauldrons are three stacked angular lames (spheres read as balls
  from above), the crest is short, there is a tabard so the lower body is cloth not blue, and the
  gunmetal is desaturated. Skeleton/archer bones went two stops darker and warmer.

Verified with headless screenshots: menu, select (threat + best score), depths 1/3/8/10/12/16,
endless 1, win, lose, pause. **Zero console errors.**

## What is still weak (honest, for round 10)
- **The hero is still the weakest art in the game.** Better, but from the play camera he is a red
  cone with a gold hoop; the cape never reads because it hangs below the mantle. He needs a real
  silhouette test at 90px tall, not at menu scale.
- **Depth 1 is still short** (~40s for a human, 7s for the bot). The first two depths want a
  scripted beat — a narrow corridor, a single elite — not just fewer foes.
- **The bot is a much better player than a human** (perfect aim, no reaction time), so every
  "length" number in these notes is an optimistic floor. Nobody has played 16 depths in a row.
- **No touch/gamepad support**, and no difficulty options — a player who hates the ring discipline
  has no way to ease in.
- **The floor still washes to one hue in the void and ember biomes**; I cut the cold-shadow push in
  half but the fire light is still the only value structure in those rooms.
- **Waves announce themselves but do not vary their shape.** Every wave is "N foes from the far
  half". A pincer, a corridor push, or a wave that spawns *around* you would add real variety.
- **The endless card has no leaderboard of its own** beyond `save.eb`; there is no streak, no seed
  and no daily, which is where the replay value of a roguelite usually lives.
