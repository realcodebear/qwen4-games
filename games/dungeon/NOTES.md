# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash, Shift/RMB dash-roll with i-frames. Clear 3-4 WAVES -> portal opens -> ride it down.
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
  VFX, second wind; legibility pass (traps, dash meter, cards, boss bar); **ring-discipline AI**
  (only 1-3 foes close in, the rest orbit) — the single best change to the fights.
- **R7-R8** killed every placeholder look (floor relief, S-curve grade, hero rebuild, rune circle
  -> pooled `flash()`, architecture pulled down); BULWARK (frontal block, flank for 2.5x),
  SPLITTER, BONEWRIGHT, THE GRINDER, UNLIT DEPTHS, depths 13-16.
- **R9-R10** WAVES (every depth is several companies), score + best-per-depth, economy, chain
  payouts, stone-chamber reverb; camera 52->44 deg, hero rebuilt against a silhouette test,
  3-wave roster on every depth.
- **R11-R12** lens 8.85 m + a **screen-space solver** that keeps the knight in a fixed box;
  the lighting rig was inverted (fire is the key), the floor darkened and wetted, the slash became
  a narrow streak, pillars fade on line of sight.
- **R13** SPITTER (acid pools), MIMIC (disguised chest), BURROWER (dives, erupts), **ELITES** with
  FRENZIED / WARDEN / VOLATILE affixes, depths 17-20, pincer waves, boss-count fix.

## Round 14 — FUN AND DEPTH: the crypt could not stay alive long enough to be a fight
Brief was fun/depth/curve/rewards/juice. I shot the whole flow first (menu, depth 1 x4 beats,
depth 3, depth 6, depth 12, win, lose) and the shots said the game was two bugs and a pacing
problem, not a content problem.

### The 10 worst problems I saw
1. **A DEPTH WAS ELEVEN SECONDS.** The autopilot cleared depth 1 with 0 hits in 11.4 s. Every foe
   had 1-5 HP, the blade dealt 1-2 over a 130-degree arc that hit everything in it, so nothing
   could live long enough to be scary, worth prioritising, or build a curve on.
2. **UNCLAMPED POINT SPRITES.** `gl_PointSize=aSize*(62/-mv.z)` — any spark a metre from the lens
   was a 280 px additive disc. Every hit near the knight was a featureless white bubble that ate
   him. This is the "white blob" that has been in every round's shots.
3. **THE SLASH WAS THE BRIGHTEST THING IN THE GAME.** A 3.15 m-radius, 2.05-rad crescent at 0.85
   additive: a 300 px white sickle thrown over the hero and half the room.
4. **IMPACT FLASHES WERE FILLED DISCS UP TO 12 m ACROSS** (death 4.4 r, chain 4.5 r, volatiles
   5.4 r), additive, with bloom. The room went white exactly where the fight was.
5. **THE CHAIN COUNTER WAS A 32 px GOLD WORD AT BOTTOM CENTRE**, sitting on top of the hint line at
   the pixel you read the tutorial in.
6. **THERE WAS NOTHING TO DO IN A ROOM BESIDES "KILL EVERYTHING".** One goal per depth, one
   reward (a number). No reason to fight a depth any particular way.
7. **YOU COULD NOT SEE THE FIGHT.** The lens frames the knight, so the pincer wave that arrives
   behind you is simply not drawn; the ambush reads as unfair. There was no off-screen indicator
   anywhere in the game.
8. **THE DEPTH RAMP WAS TUNED FOR DEAD FOES.** hpMul 1+0.085/depth on top of a 2.5x health
   retune would have made a depth-20 slime a 14-hit sponge.
9. **THE QUIET ROOM SNAP-ZOOMED.** R13 pulled the lens 1.5 m in the instant a room emptied, so
   every wave break was a zoom-punch and every wave start a zoom-out.
10. **THE WIN PANEL NEVER MENTIONED WHAT YOU ACHIEVED** beyond one line of stats, and there was no
    tally of anything you had chosen to chase.

### What I changed
- **COMBAT CURVE.** Fodder health is ~2.5x (slime/bat 3, skeleton/archer 4, knight 9, wraith/cultist
  6, bulwark 16, necro 18, spitter 8, mimic 12, burrower 10), bosses ~1.6x (kings 30, golems 46,
  colossus 56). A slime is two committed swings, a knight is eight. The depth ramp itself is now
  gentler (1+0.048/depth) because difficulty comes from roster, elites and bounties, not a factor.
- **ROSTER NEARLY DOUBLED** at the front (4.6x on depth 1, 3.6x on 2-3, 2.5x+ after), cap 26 -> 34
  past depth 6, and **depths 10+ get a FOURTH company**. Measured: depth 1 is 21 s for a perfect
  bot (was 11), depth 2 runs past 30 s with the bot taking 3 hits.
- **BOUNTIES — a new goal system.** Two side goals per depth, picked deterministically from a pool
  of 7 (CHAIN N IN ONE BREATH / BANK ◈N / FINISH UNDER Ns / CLEAVE N FOES / SLAY A CROWNED FOE /
  NOT ONE SCRATCH), thresholds scale with the depth, elite bounties only unlock from depth 6.
  They are chips under the objective bar, ticked live, turn green with a chime and pay plunder and
  score the moment they land, and the win panel tallies them and names what you missed.
- **THE WHITE BLOB IS DEAD.** Point size clamped to 54 px, the near plane pushed to 2.6 m, alpha
  falls off with distance. Impact flashes are **shockwave rings** now (new `shockTex` annulus,
  expanding instead of shrinking, radius hard-capped at 2.8 m) so the stone under the blow stays
  readable. Slash crescent: 2.55 m radius, 0.34 peak, 0.20 s.
- **CHAIN IS A HUD WIDGET** on the left rail: the number, the live score multiplier, and a bar that
  drains to the next payout — so the chain is something you can *see running out*, not a word
  lying on the floor.
- **OFF-SCREEN THREAT PIPS.** Twelve pooled DOM chevrons on the frame edge point at every live foe
  that is not in shot, fading with distance, gold for elites. The pincer wave is now readable as a
  pincer instead of an ambush.
- **CAMERA**: the quiet pull-in is 0.5 m instead of 1.5 m and the base lens is 9.15 m — the beat
  between waves no longer snaps.

### Verified headlessly
menu, depth 1 (win), depth 2 (30 s, 3 hits), depth 3, depth 6 (fight + bounties + pips), depth 12,
win panel, death panel. **Zero console errors, 60 fps** (one 43 fps frame with 34 foes alive).

## What is still weak (honest, for round 15)
- **THE NEW HEALTH NUMBERS ARE UNTUNED BY HAND.** I scaled by eye and measured with a bot that
  never misses. A human will feel the knight (9 HP) and the bulwark (16 HP) as sponges at depth 14
  and the necro's raised skeletons as a stall. Every family needs a real pass.
- **THE FRAMING IS STILL THE WORST THING IN THE GAME.** At 9.15 m the knight is a third of the
  frame height, the room clamp lets a pillar or a wall take the left third (depth 6 shot), and in
  a quiet room the bottom 40% is bare floor. This has been "the honest fix is architectural" since
  R13 and nobody has done it.
- **BOUNTIES ARE NOT YET A REWARD LOOP.** They pay plunder, but plunder is spent at the altar
  between runs; there is no meta reward, no streak, no unlock tied to them, and the pick is
  deterministic so you see the same two every retry. Rotate, and pay something permanent.
- **NO DIFFICULTY OPTIONS, NO TOUCH OR GAMEPAD** (unchanged since R11). A player who loses at
  depth 3 has only "retry" or "quit".
- **THE FAR WALL IS STILL FLAT** (unchanged since R12): mid-value brick, no relief, no cornice.
- **THE HERO IS STILL A STACK OF BOXES** and his sword is still longer than he is tall.
- **THE DEATH BEAT IS STILL A FREEZE.**
- **ELITES STILL HAVE NO OFF-SCREEN PORTRAIT** — the pips mark them in gold now, but the crowned
  foe itself has no marker in the world when it is close.

### R14b — the balance pass I could measure
First pass made the late game *harder* than I found it (the bot died on depth 12 in 13 s both
before and after, but a boss depth should not be a marathon). Second pass: boss health bumped only
1.2x (kings 24, golems 36, colossus 42), **boss-depth escorts halved** (a boss is a duel plus a
guard, not a duel plus a second depth), the fourth company only on NON-boss depths, and mercy
invulnerability after a hit raised 1.25 s -> 1.75 s. Verified: depth 5 completes as BOSS SLAIN in
28 s with the bounty tally on the panel, depth 1 wins in 21 s for a perfect bot, depth 2 runs past
30 s, zero console errors on every route.
