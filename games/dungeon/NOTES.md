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
- **R9-R10** lens 8.85 m + a **screen-space solver** that keeps the knight in a fixed box; the
  lighting rig was inverted (fire is the key), the floor darkened and wetted, the slash became a
  narrow streak, pillars fade on line of sight.
- **R11-R12** WAVES (every depth is several companies), score + best-per-depth, economy, chain
  payouts; camera 52->44 deg, hero rebuilt against a silhouette test, 3-wave roster on every depth.
- **R13** SPITTER (acid pools), MIMIC, BURROWER, **ELITES** with FRENZIED / WARDEN / VOLATILE
  affixes, depths 17-20, pincer waves, boss-count fix.
- **R14** combat-curve retune (fodder ~2.5x hp, gentler depth ramp), roster nearly doubled at the
  front, **BOUNTIES** (two side goals per depth, ticked live, tallied on the panel), chain counter
  moved from the floor to a left-rail HUD widget, **off-screen threat pips**, boss-health and
  boss-escort rebalance.
- **R15** killed the additive white blob system (flash capped at 1.7 m, shockwave rim only,
  particle alpha 0.62->0.34), spawn tells shrank, sword shortened to a hand-and-a-half, floating
  text punched and clamped, banner moved to 23%, sticky select footer + DESCEND button, keyboard
  path into every panel, death beat drains the colour out of the crypt.

## Round 16 — THE FIRST TEN SECONDS: BUGS, CONTROLS, CAMERA, GAME FEEL
Brief: the game has to feel responsive and satisfying the moment it starts. I shot the menu, the
select screen, the opening two seconds of depth 1, slashes, dashes, a bot run of depth 1, depth 9,
the pause card, the death beat and the win panel, and looked at every PNG.

### The 10 worst problems I saw
1. **THE OPENING WAS A PILE-ON.** The first company landed 5.2-8.0 m out with no approach beat and
   hop-speed slimes were **within 1.5 m of the knight 1.9 s later** — before the depth banner had
   finished, before the objective bar had been read. Every round since R11 has listed this as
   "still weak" and nobody had touched it.
2. **THE CURSOR WAS INVISIBLE.** The aim point was a 1.15 m pale-blue ring at 0.26-0.55 opacity
   lying flat on brown stone. In *every* screenshot of *every* round you could not find where the
   mouse was pointing — in a game whose whole control scheme is the mouse.
3. **EVERY SWING COST YOU YOUR CURSOR.** The reticle and the reach wedge were hidden for the entire
   0.25 s attack cooldown, i.e. through the whole of every combo.
4. **A SWING HAD ONE OUTCOME.** Hit or whiff, the only difference was a sound at mix volume. There
   was no hit marker, no whiff puff, nothing that told you the blade had missed.
5. **THE BOTTOM OF EVERY FRAME WAS STILL DEAD STONE** — the fifth consecutive round to list it. The
   lens sits 7.9 m behind the knight; the ground between camera and subject is empty by definition,
   and it is worse whenever he backs into a wall and the solver cannot follow him.
6. **THE KNIGHT WAS SMALL AND LOW.** 8.55 m of lens at NDC -0.255 made him a ~130 px figure with a
   quarter of the frame as empty floor under his feet.
7. **THE AIM WAS A COIN FLIP.** The slash cone is 132 degrees wide but you still have to *point* at
   the thing first, and at this camera angle "is that slime under the cursor or 40 cm left of it"
   decides whether you connect. Half the early misses were the cursor right and the blade a hand
   wide off.
8. **SPAWN TELLS WERE STILL RUNE CIRCLES.** R15 shrank them from 3 m to 1.9 m but left the same
   hard red tick-marked disc — the level-editor look it was meant to remove.
9. **THE SLASH WAKE WAS A GREY SMEAR.** A 2.55 m additive annulus at 0.26 reads as a dirty patch on
   the lens, not as a blade cutting air, and the spark column at its origin bloomed white.
10. **THE FRAME WAS THREE STACKED HUD STRIPS** (depth / wave / bounties) with 10 px bounty chips,
    plus a control legend and a hint line stacked in the same bottom 90 px as the dead floor.

### What I changed
- **THE APPROACH BEAT (problem 1).** The opening company now lands **7.4-10.2 m** out, rises over
  1.45 s instead of 0.9, and each opener carries `e.calm = 2.2`: for the first two seconds it walks
  in at **46% speed**, holds a **6.4 m** personal ring and is pushed back out of it. First contact
  now lands around 2.6 s and you watch it arrive. Verified: at 2.4 s the nearest slime is 6.6 m
  out, at 3.8 s 4.0 m — instead of 1.5 m at 1.9 s.
- **THE CURSOR IS A RETICLE (2, 3).** New canvas texture: bright core, four cardinal ticks, thin
  ring, cold steel-blue — and it **snaps to amber and swells the instant a foe is inside the slash
  arc**, which is the "swing now" signal the game never had. It is drawn **always**; only the reach
  wedge still breathes with the cooldown.
- **HIT MARKERS + WHIFFS (4).** A hard X stamps at the cursor for 160 ms when the blade connects;
  a dim grey X plus a puff of cut air plus a new low `sfx.whiff()` when it does not. Pooled, 8
  instances, no per-frame allocation.
- **AIM ASSIST (7).** A swing snaps 85% of the way onto the nearest foe inside a 34-degree cone of
  the cursor and inside reach. Pointing at something now means hitting it.
- **THE DEAD FOREGROUND IS GONE (5).** There is now a **broken crypt parapet locked to the lens** —
  a canvas-silhouetted stone skyline on a plane parented to the camera at z=-1.62, unlit,
  depthTest off, occupying the bottom ~12% of the frame. It gives the shot a foreground plane,
  hides the bottom crop, and works whether the knight is mid-room or jammed in a corner. (The first
  attempt was 4x too tall and covered 40% of the frame; resized to a 0.34 m plane at y=-0.545.)
- **THE KNIGHT IS BIGGER AND HIGHER (6).** Lens 8.55 -> **7.85 m**, knight NDC -0.255 -> **-0.185**.
  He is ~12% larger and the arena fills more of the frame.
- **SPAWN TELLS ARE EMBERS (8).** `groundMark()` takes a texture; both spawn tells now use the soft
  radial glow instead of the rune disc, warmer and larger. Only real threat telegraphs are hard
  rings now.
- **THE FIRST SECOND IS ONE ENEMY, NOT FOUR.** The opening arc sends two foes first and two more
  0.35-0.75 s later.

### Verified headlessly
menu -> select -> DESCEND -> depth 1 (bot, 60 fps, 3 waves, win panel with three numbered boons);
depth 3 pause/resume/R; depth 9 (wraiths, hazards, elites) 60 fps; forced death (drained beat ->
panel); forced win. **Zero console errors on every route.** One self-inflicted bug found and fixed
during the round: an edit dropped `const graceK` and threw `graceK is not defined` every frame —
caught on the first re-shoot.

## What is still weak (honest, for round 17)
- **THE HERO IS STILL A STACK OF BOXES AND READS BADLY FROM BEHIND.** The play camera is over his
  shoulder, so what you actually look at for the whole game is two grey pauldron slabs, a gold disc
  and a dark cape. The menu shot (he faces the lens) is far better than the play shot. Nobody has
  rebuilt the back of him in six rounds.
- **THE FAR WALL IS STILL FLAT** (unchanged since R12): mid-value brick, no relief, no cornice.
- **THE PARAPET IS A FLAT SILHOUETTE.** It works but it is a smooth dark band with a jagged top
  edge — no parallax, no lighting response, and it will read as a paste-on if the camera ever
  pitches hard. It should be real geometry with the torch rig on it.
- **CORNER FRAMING IS STILL BAD.** `camTarget.x` is clamped 4.2 m off each side wall (R15) to kill
  the wall slab, so a knight in a corner is pushed off-centre with a pale wall in shot and the
  pips do all the work. The two problems are the same problem and nobody has solved both.
- **BOUNTIES ARE STILL NOT A REWARD LOOP** (unchanged since R14): plunder is spent at the altar,
  there is no streak, no unlock tied to them, and the pick is deterministic per depth.
- **NO DIFFICULTY OPTIONS, NO TOUCH OR GAMEPAD** (unchanged since R11). A player who loses at
  depth 3 still has only "retry" or "quit".
- **THE SLASH WAKE IS STILL A SMEAR** (problem 9 was listed but only the spawn tells got fixed):
  the crescent is still a 2.55 m additive annulus at 0.26 with a blooming white column at its
  origin. It should be a short bright edge streak that follows the blade.
- **HEALTH NUMBERS ARE STILL UNTUNED BY HAND** — the bot never misses; a human will feel the knight
  (9 hp) and bulwark (16 hp) as sponges at depth 14.
- **THE HUD IS STILL THREE STRIPS** and the bounty chips are 10 px. Problem 10 was not addressed.
