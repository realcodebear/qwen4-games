# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash, Shift/RMB dash-roll with i-frames. Clear 2-3 WAVES -> portal opens -> ride it down.
**20 hand-built depths** + Endless, 6 biome palettes, hazard terrain, an unlit-depth mode,
17 foe families incl. ELITES with affixes, per-depth **BOUNTIES**, a between-depth boon draft, a
relic altar, score + best-per-depth, stars, localStorage.
`#all` = all unlocked, `#lvlN` jumps straight to a depth.

## Earlier rounds (compressed)
- **R0-R3** skeleton (menu/select/play/win/lose, pooled particles, WebAudio, endless), floor+wall
  texture, camera, sword-trail shader, telegraph rings, pause, combo, coins; warm/cool light rig +
  colour grade (**grade must run BEFORE bloom** or the frame renders half dark); 12 depths, 6
  biomes, relic altar, boss dais.
- **R4-R6** boon draft, traps + lava, full sound design + reverb, boss phase two, per-family death
  VFX, second wind; legibility pass; **ring-discipline AI** (only 1-3 foes close in, the rest
  orbit) — the single best change to the fights.
- **R7-R8** killed every placeholder look; BULWARK (frontal block, flank for 2.5x), SPLITTER,
  BONEWRIGHT, THE GRINDER, UNLIT DEPTHS, depths 13-16.
- **R9-R10** WAVES (every depth is several companies), score + best-per-depth, economy, chain
  payouts; camera 52->44 deg, hero rebuilt against a silhouette test, 3-wave roster on every depth.
- **R11-R12** lens 8.85 m + a **screen-space solver** that keeps the knight in a fixed box; the
  lighting rig was inverted (fire is the key), the floor darkened and wetted, the slash became a
  narrow streak, pillars fade on line of sight.
- **R13** SPITTER (acid pools), MIMIC, BURROWER, **ELITES** with FRENZIED / WARDEN / VOLATILE
  affixes, depths 17-20, pincer waves, boss-count fix.
- **R14** combat-curve retune (fodder ~2.5x hp, gentler depth ramp), roster nearly doubled at the
  front, **BOUNTIES** (two side goals per depth, ticked live, tallied on the panel), chain counter
  moved from the floor to a left-rail HUD widget, **off-screen threat pips**, boss-health and
  boss-escort rebalance.

## Round 15 — FULL PLAYTHROUGH POLISH
Brief: menu -> win/lose -> restart, zero console errors, steady 60 fps, every rough edge. I shot
the whole flow (menu, select, depth 1 win, depth 2 win, depth 5 boss, death, panels) and looked at
every PNG. The game was still being eaten by the same three things every round since R11: white
blobs, bad framing, and unreadable feedback.

### The 10 worst problems I saw
1. **THE WHITE BLOB IS NOT DEAD.** R14 capped `flash()` at 2.8 m radius, then *expanded the ring to
   1.55x that*, so a "capped" impact was an 8.7 m additive white disc with bloom on it. Two slimes
   dying side by side whited out half the fight. This has been the #1 visual bug in every shot of
   every round.
2. **THE SPAWN TELEGRAPHS WERE DEBUG DECALS.** Four overlapping 3 m bright-red *rune circles* with
   tick marks painted across the floor at the start of every depth. The crypt looked like a level
   editor, and the foes inside them were invisible.
3. **ADDITIVE SPARKS SATURATED TO WHITE.** 14-46 additive points spawned on the same pixel at
   0.62 alpha each — any kill or blast was a featureless white flame, independent of the floor
   flash. This was the second half of problem 1 and nobody had looked at the particle shader.
4. **THE BOTTOM FIFTH OF EVERY FRAME WAS BARE FLOOR.** The knight was pinned at NDC -0.235, dead
   centre, so the fight sat above the middle and the foreground was dead stone. Worst composition
   complaint since R11.
5. **THE SIDE WALL WAS A SLAB DOWN THE LEFT THIRD.** The aim point could be clamped 1.9 m off a
   side wall while the lens rides directly over the aim point, so fighting in a corner put a flat
   pale wall across a quarter of the frame.
6. **THE SWORD WAS LONGER THAN THE KNIGHT.** A 1.05-unit blade on a shoulder at 1.06, raised, threw
   a metre of steel past the top of his helm. He read as a figure carrying a flagpole.
7. **THE FLOATING FEEDBACK WAS UNREADABLE AND MIS-ANCHORED.** "5x" was a 20 px word anchored by its
   top-LEFT corner, so it floated down-and-right of the kill it described and slid off the frame
   near an edge. It was the only signal that a hit had landed.
8. **THE DEPTH BANNER WROTE STRAIGHT THROUGH THE HUD.** At `top:15%` the 40 px title landed on the
   objective bar and the bounty chips.
9. **THE SELECT SCREEN HAD NO VISIBLE WAY IN.** 21 cards + header pushed the button row below the
   720 px fold, so the only entry point was knowing to click a card. The header also said
   "depth 1 unlocked" even under `#all`.
10. **THE DEATH BEAT AND THE PANELS WERE SLOPPY.** The slow-mo push-in ran in full colour (it read
    as a stutter), the boss health bar stayed pinned *over* the "YOU FELL" panel, the boon cards
    looked like paragraphs with no affordance and were mouse-only, and there was no keyboard path
    into a depth at all.

### What I changed
- **THE BLOB SYSTEM IS GONE.** `flash()` is capped at 1.7 m radius, the shockwave rim grows to only
  1.15x (max ~3.9 m of floor), peak opacity 0.42 -> 0.30, and `shockTex` is now a thin bright rim on
  a mostly EMPTY disc (0.95-alpha band at 0.68R -> 0.55 at 0.80R, nothing inside 0.62R). The
  particle fragment alpha dropped 0.62 -> 0.34 and the point-size clamp 54 -> 36 px, so stacked
  sparks read as sparks. Verified on depth 1, 2, 5 and 6: no frame has a white patch over the fight.
- **SPAWN TELLS ARE EMBERS.** 3.0 m -> 1.9 m, dimmer red, plus a small dust puff so the spot reads
  as "something is clawing up through here" instead of a rune circle.
- **FRAMING.** Base lens 9.15 -> 8.55 m and the knight to NDC -0.255 with a wider solver box, so he
  is bigger and the dead foreground is a sliver; the aim point now keeps 4.2 m of air off each side
  wall (was 1.9), which kills the wall slab. The tighter frame is safe because R14's off-screen
  pips already cover what it drops.
- **SWORD** shortened to a hand-and-a-half (blade 1.05 -> 0.78, tip 1.22 -> 0.92): the point clears
  the helm by a hand's width.
- **FLOATING TEXT** is centred on the target, clamped inside the frame, 20 -> 27 px (36 px for a
  chain), fully outlined, and it PUNCHES (scale .5 -> 1.1) instead of drifting.
- **BANNER** moved to 23% — a title card below the HUD, above the fight.
- **SELECT SCREEN**: sticky footer, tighter cards, and a **DESCEND · DEPTH N** primary button so the
  menu is one click from the fight. Header names the frontier and says "every depth unlocked" under
  `#all`. ENTER works from here too.
- **RESULT PANELS**: boon cards are numbered and take **1 / 2 / 3**; **R** restarts from win or
  lose; the boss bar no longer floats over the death panel; the death beat drains the colour out of
  the crypt (`filter:saturate(.18) brightness(.62)` on the canvas, 0.95 s -> 1.25 s) so the loss
  lands.
- **WAYPIP** clamped to 120 px from each edge so the PORTAL label can no longer be cut in half.

### Verified headlessly
menu -> select -> DESCEND -> depth 1 win in 18.1 s; depth 2 win in 25.6 s (4 hits, bounty tally on
the panel); depth 5 boss depth; depth 6 fight with pips and bounties; forced death (drained beat ->
panel); forced win panel with three numbered boons. **Zero console errors on every route, 60 fps
throughout** (57-58 on the first frame after a level load only).

## What is still weak (honest, for round 16)
- **THE FOREGROUND IS STILL DEAD STONE.** -0.255 helped but the bottom ~15% is still bare floor in
  a room-centred frame. The honest fix is architectural: a near parapet, a floor-level fog band or
  a foreground arch that the lens always shoots through. Nobody has done it in five rounds.
- **THE FAR WALL IS STILL FLAT** (unchanged since R12): mid-value brick, no relief, no cornice.
- **RING DISCIPLINE FAILS AT SPAWN.** Four slimes can land on the knight in the opening second and
  he is simply not drawn — the opening arc places them 5.2-8.0 m out but they close before the
  player can react. The opening company needs a 1.5 s "approach" beat or a wider minimum radius.
- **THE HERO IS STILL A STACK OF BOXES** and the pauldrons read as two grey slabs from behind.
- **BOUNTIES ARE STILL NOT A REWARD LOOP** (unchanged since R14): plunder is spent at the altar,
  there is no streak, no unlock tied to them, and the pick is deterministic per depth.
- **NO DIFFICULTY OPTIONS, NO TOUCH OR GAMEPAD** (unchanged since R11). A player who loses at
  depth 3 still has only "retry" or "quit".
- **THE AIM CURSOR IS A BIG PALE RING** on the floor that can sit on top of the control legend.
- **HEALTH NUMBERS ARE STILL UNTUNED BY HAND** — the bot never misses; a human will feel the knight
  (9 hp) and bulwark (16 hp) as sponges at depth 14.
