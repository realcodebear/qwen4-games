# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash, Shift/RMB dash-roll with i-frames. Clear 3 WAVES -> portal opens -> ride it down.
**20 hand-built depths** + Endless, 6 biome palettes, hazard terrain, an unlit-depth mode,
17 foe families incl. ELITES with affixes, a between-depth boon draft, a relic altar, score +
best-per-depth, stars, localStorage.
`#all` = all unlocked, `#lvlN` jumps straight to a depth.

## Earlier rounds (compressed)
- **R0-R1** skeleton (menu/select/play/win/lose, pooled particles, WebAudio, endless), floor+wall
  texture, camera rebuild, sword-trail shader, telegraph rings, pause, combo, physical coins.
- **R2 (art)** warm/cool rig with real brazier lights, colour-grade ShaderPass (**must run BEFORE
  bloom** or the frame renders ~50% too dark), rebuilt hero and foes, contact shadows, gilded HUD.
- **R3 (content)** 12 depths, 6 biomes with their own palettes and props, 4 new foes, relic altar
  with 10 permanent relics, boss dais set piece.
- **R4 (fun)** boon draft after every depth, spike traps + lava pools, full sound design + crypt
  ambience, tighter camera, boss phase two, per-family death VFX, second wind.
- **R5 (polish)** fixed the stuck rune circle, brighter menu, iron-grate traps, de-saturated biomes,
  restyled the dash meter, legible locked cards, framed boss bar.
- **R6 (feel)** ring-discipline AI (only 1-3 foes close in, the rest orbit), hero rebuild v1,
  tighter/snappier camera, spawn waves, combat cadence.
- **R7 (art)** killed every placeholder look: the floor re-relieved, a real S-curve grade, hero
  rebuilt (capelet, crest, own key light), the 7-metre gold rune replaced by a pooled `flash()`,
  architecture pulled two stops down.
- **R8 (content)** BULWARK (frontal slashes BLOCKED, wall-bash = 1.7s stun, flank for 2.5x),
  SPLITTER, BONEWRIGHT (kites, raises 3 skeletons), THE GRINDER, UNLIT DEPTHS, depths 13-16,
  a teaching line for every new idea.
- **R9 (fun)** WAVES (every depth is 3 companies), score + best-per-depth, a real economy, a
  difficulty curve that is not flat, chain payouts, a wider camera, tamer bloom, magma under
  crust, an audio bus with a generated stone-chamber reverb, a tell on the bone mill.
- **R10 (art/length)** camera pitch 52->44 deg and the lens pulled in, the hero rebuilt against a
  written silhouette test (bright steel top, angular pauldrons, oxblood only as the cape behind),
  the unlit depth given a real moonshaft + drained floor, afterimages thinned, every depth made
  3 waves with a 3.1x roster on 1-2, score re-weighted toward the fight, HUD plaque positions.
- **R11 (feel)** lens 10.4 -> 8.85 m, fov 47, and a **screen-space solver** that keeps the knight in
  a fixed box (he used to sit 72% down the frame). Widening is driven by the FARTHEST live foe.
  The opening company spawns in an arc AHEAD of him. Slow-motion death beat, notched dash rune,
  soft kill stains, pillars fade on the line of sight.
- **R12 (art)** the floor was never a lighting problem — a 0.95-alpha "fake AO" gradient was. The
  rig was inverted (fire is the key, four new sconce point lights, hemisphere 0.26), the floor was
  darkened and wetted, the slash became a narrow streak of air, the apron fades into fog, the hero
  got warm mid-value plate, the menu reframed on him, and the depth select got biome colour.

## Round 13 — NEW CONTENT: THREE NEW FAMILIES, ELITES, FOUR MORE DEPTHS
Brief was content, so this round grew the game instead of repainting it. Shot the whole flow first
(menu, depth 1/8/16/17/18/19/20/21, a win, a loss, the select screen) and then built.

### The 10 worst problems I saw
1. **TWELVE ROUNDS OF NOTES AND NO NEW VERB.** R8 was the last content round; everything since was
   art and camera. The roster had not grown, so depths 13-21 were the same six decisions.
2. **BOSSES SPAWNED IN DUPLICATES.** `buildWaves` scaled the roster by 2.15x-3.1x and ROUNDED, so
   `{colossus:1}` became TWO Colossi and `{slimeking:1}` two Kings — two boss bars fighting over
   `bossE`, and a boss depth that was not a boss duel.
3. **WAVES 2 AND 3 ONLY EVER ARRIVED FROM THE FAR HALF.** `spawnWaveFoes` non-opening branch picked
   `z in [-hz, -0.1hz]` every time: the half of the room behind you was always safe, so the second
   two thirds of every depth were the same fight you had already won.
4. **NO VARIATION INSIDE A WAVE.** Every foe of a type was identical in every depth; nothing in a
   room was worth prioritising and nothing was worth fearing.
5. **THE FOUR NEW DEPTHS SAID "undefined"** on the select screen (`DESCS` had 16 entries).
6. **THE NEW FAMILIES HAD NO ICONS** — `depthIcon` fell through to the default box for all three.
7. **ACID POOLS BLOWED OUT TO WHITE** (0.85 opacity + bloom) — unreadable as floor, and it ate the
   pixel the fight was happening on.
8. **A QUIET ROOM HELD THE LENS AT MAX DISTANCE**, so the beat between waves was the emptiest frame
   in the game: 40% bare stone, knight small in the middle.
9. **COINS WERE FLAT YELLOW ELLIPSES** (`rotation.z=0.5` forever) — loot you could not see landing.
10. **THE FIRST BURROWER MESH READ AS A WOODEN BARREL** from the 44-degree camera: a ribbed dome and
    nothing else, no head, no limbs, no direction.

### What I changed
- **SPITTER (the bile toad)** — never closes; shells the floor. A ballistic glob (pooled, arcing,
  trailing sparks) lands on a ring you can read and leaves a **hissing acid pool** for 4 s. The pool
  burns you AND every foe in it, so luring a pack through your own acid is a tactic. A spitter you
  kill ruptures and leaves a smaller pool where it stood.
- **MIMIC (the chest)** — lands disguised: closed lid, a spill of gold, no movement, counts as a foe.
  Walk within 3.2 m (or hit it) and the lid snaps, the throat and teeth appear, it screeches and
  lunges for 2.5x contact damage. Kill it while it is still furniture and it pays "CHEST CRACKED".
- **BURROWER (the grave crawler)** — dives (0.55 s tell), then travels **under the stone** as a dirt
  mound: untargetable (the blade throws dirt and says UNDER), fast, churning dust. It erupts under
  you with a shockwave. You cannot fight it buried — you have to bait the eruption.
- **ELITES.** From depth 7 a rising chance (10% -> 42%, more in endless) crowns one foe per wave:
  2.3x hp, 3x plunder, 1.18x size, a coloured rune ring + floating crown + floor pool, and one
  affix — **FRENZIED** (1.55x speed, shells twice), **WARDEN** (frontal blows reduced to 34% and
  bounced back, flank it), **VOLATILE** (detonates on death, hurting the pack and you). Announced
  with a banner + a new sound; the win panel counts ELITES SLAIN.
- **FOUR NEW DEPTHS (17-20)**: The Charnel Pit (mimics), The Acid Warren (spitters), The Underthing
  (burrowers), The Vault of Kings (a golem boss in a mined vault). NDEPTH 16 -> 20, endless cards
  for all three new families, select-screen descriptions, icons and threat ratings.
- **PINCEr WAVES**: later companies now arrive in an arc around the knight, and the LAST company
  comes in on two opposite bearings — the room behind you is no longer safe.
- **BOSS COUNT FIXED**: `ETYPES[t].boss` types are always exactly one.
- **POLISH**: the objective line turns orange and names the affix while an elite lives, acid pools
  are a stain now (0.62 max alpha, 3.4 s), the lens pulls 1.5 m IN when no foe is
  alive, coins spin on their axis and catch the torchlight, the burrower got a segmented abdomen,
  a long drill snout and mandibles, `DBG.foes()` prints state/elite, `DBG.spawn/spawnAll/elites`
  exist so the new families can be reviewed headlessly.

Verified headlessly: menu, select (21 cards), depths 1/3/12/14/17/18/19/20/21, an autoplayed win,
the death panel, an autoplayed elite wave. **Zero console errors, 60 fps.**

## What is still weak (honest, for round 14)
- **THE NEW FAMILIES ARE NOT YET BALANCED.** The dumb autopilot still dies on depth 17 in ~17 s
  (mimics bait it, acid punishes standing still). Reveal radius is down to 2.6 m, the first mimic
  depth lost its bombers, and later waves get +0.35 s grace — but a human-tuned pass is wanted.
- **THE BURROWER IS STILL A DOME FROM ABOVE.** It reads better than R13 but at 44 degrees you see
  carapace, not creature. It needs a top-down-readable silhouette (spine ridge + visible wake).
- **NO ELITE PORTRAIT OR TIMER** — the objective line now carries "ELITE WARDEN ·" in orange, but
  there is no marker over the crowned foe itself when it is off-screen.
- **THE FAR WALL IS STILL THE FLATTEST THING IN THE FRAME** (unchanged since R12): even mid-value
  brick, no relief, no grime, no cornice.
- **CORNER FRAMING IS STILL BAD** — the room clamp caps the solver, so depth 20 fights happen with
  a wall across the left third. The honest fix is architectural.
- **THE DEATH BEAT IS STILL A FREEZE** and the hero is still a stack of boxes (no outline pass).
- **NO TOUCH OR GAMEPAD SUPPORT, NO DIFFICULTY OPTIONS** (unchanged since R11).
- **DEPTH 1 IS STILL ~12 SECONDS** for a good player.
