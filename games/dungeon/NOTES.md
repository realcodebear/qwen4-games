# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash, Shift/RMB dash-roll with i-frames. Clear 3-4 WAVES -> portal opens -> ride it down.
**24 hand-built depths** + Endless, 6 biome palettes, hazard terrain, an unlit-depth mode,
**20 foe families** incl. ELITES with affixes, per-depth **BOUNTIES**, a between-depth boon draft,
a relic altar, score + best-per-depth, stars, localStorage.
`#all` = all unlocked, `#lvlN` jumps straight to a depth.

## Earlier rounds (compressed)
- **R0-R3** skeleton (menu/select/play/win/lose, pooled particles, WebAudio, endless), floor+wall
  texture, camera, sword-trail shader, telegraph rings, pause, combo, coins; warm/cool light rig +
  colour grade (**grade must run BEFORE bloom** or the frame renders half dark); relic altar, dais.
- **R4-R6** boon draft, traps + lava, full sound design + reverb, boss phase two, per-family death
  VFX, second wind; legibility pass; **ring-discipline AI** (only 1-3 foes close in, the rest orbit)
  — the single best change to the fights.
- **R7-R8** killed every placeholder look; BULWARK (flank for 2.5x), SPLITTER, BONEWRIGHT,
  THE GRINDER, UNLIT DEPTHS, depths 13-16.
- **R9-R10** lens + a **screen-space solver** that keeps the knight in a fixed box; the lighting rig
  was inverted (fire is the key); the slash became a narrow streak; pillars fade on line of sight.
- **R11-R12** WAVES (every depth is several companies), score + best-per-depth, economy, chain
  payouts; camera pitch settled ~44 deg, hero rebuilt against a silhouette test.
- **R13** SPITTER (acid pools), MIMIC, BURROWER, **ELITES** with FRENZIED / WARDEN / VOLATILE
  affixes, depths 17-20, pincer waves, boss-count fix.
- **R14** combat-curve retune, roster nearly doubled at the front, **BOUNTIES**, chain counter
  widget, **off-screen threat pips**.
- **R15** killed the additive white blob system; floating text clamped; sticky select footer.
- **R16** THE FIRST TEN SECONDS: approach beat, a real reticle with a "swing now" state, hit
  markers, aim assist, a lens-locked parapet, spawn tells changed to embers.
- **R17 ART DIRECTION**: pitch 42.6 -> 34 deg and the lens 1 m closer (the biggest visual change in
  the run — it finally looks like a room), the parapet built merlon by merlon and held to the bottom
  11%, the hero's BACK built (scabbard, gilded hem, heraldry, gold pauldron trim), the reticle given
  a black keyline, the wake reduced to an edge, one carved QUEST PLATE, traps turned into light,
  bone value darkened.

## Round 18 — NEW CONTENT: THREE NEW FAMILIES, FOUR NEW DEPTHS, A NEW HAZARD
Brief: real content, everything old keeps working. I shot the menu, select, depths 1/5/17/20/21-24
and ran the autopilot on the new depths; zero console errors on every route.

### The 10 worst problems I saw
1. **NOTHING NEW SINCE R13.** 17 families and 20 depths; by depth 10 every fight was a fight the
   player had already had. The round's brief, and the reason the user is still unhappy.
2. **EVERY FOE IS A SOLID COLOUR.** Slimes are glossy spheres with dot eyes; skeletons are boxes.
   No grime, no gradient, no rim light of their own — the single most "prototype" thing left.
3. **THE SLASH HAD NO WEIGHT.** Two rounds of turning the wake down left the core action as a
   1 px white thread; a swing looked like nothing happened.
4. **THE BOSS BAR SAT ON THE ARENA** at 150 px, directly over the thing it was measuring.
5. **CORNER FRAMING IS STILL BROKEN** (unchanged since R15): a knight in a corner is pushed to the
   left edge of the frame with a pale wall behind him (seen again on depth 24 this round).
6. **THE FLOOR IS ONE TILING** with a large empty expanse — no wear paths, no large-scale variation.
7. **NO AIR.** No dust in the torch beams, no haze; the room is lit but the atmosphere is empty.
8. **HAZARDS ARE ALL DISCS.** Every trap and lava pool is a circle you can walk around from any
   side; the crypt has no idea of a lane, a corridor or a crossing.
9. **THE PARAPET IS STILL A CANVAS, NOT GEOMETRY** — no parallax, no lighting response.
10. **NO SECOND MODE, NO DIFFICULTY CHOICE, NO TOUCH/GAMEPAD** (unchanged since R11).

### What I changed (content first — the brief for this round)
- **TOTEM (Bone Totem) — the healer.** Rooted, cannot chase, cannot flee, and it MENDS: every 3.4 s
  it pulses a 6 m ring and every wounded foe in it knits back +2 HP, visibly (green tint, rising
  motes, "+2" text, a hint line that names how many it mended). It lays a faint green FIELD RING on
  the floor so you can read its aura before you commit. Breaking it shatters it in a green burst.
  It is the first foe in the game that punishes you for fighting the *wrong* thing.
- **BALLISTA (Siege) — the lane.** It does not chase; it keeps 7-12 m, sidesteps, PLANTS, freezes,
  turns, and draws a 26 m **rail lane** on the floor for 1.05 s, then fires a heavy spear bolt at
  speed 19 that crosses the room with a spark wake. Step OFF the line, never run along it. A dead
  ballista's lane dies with it.
- **CHAINMAUL — the hook.** New player-side mechanic: it draws a short violet lane, and if you are
  in it you are **HOOKED** — a 0.42 s reel that drags you to it (screen shake, sparks, "HOOKED"
  text), and it winds an overhead maul swing that lands as a shockwave where you were pulled.
  **Dash breaks the chain** ("BROKE FREE"), which makes the dash a real answer instead of a get-out.
- **GRAVE SPEARS — a LINE hazard.** A grooved iron bed in the floor with nine spikes; the same
  three-beat language as the plate traps (dim -> pulsing heat glow -> erupt) but along its whole
  length, so depths get lanes you must CROSS instead of discs you orbit. Depths 22 and 24 seed 3/2.
- **FOUR NEW DEPTHS (21-24)**, each built around one new rule, all with select-screen icons and
  blurbs: *The Chained Choir* (hook + swarm), *The Siege Yard* (rail lanes + spears),
  *The Mending Vault* (two totems — kill them or nothing stays dead), *The Iron Choir* (everything
  at once). NDEPTH 20 -> **24**; the endless rotation gained three new mixes with the new families
  and spear flags; the star total is now 72.
- **FIX 3 — the slash has weight again**: wake alpha 0.50 -> 0.70, uOp 0.26 -> 0.34, arc 1.50 ->
  1.66 rad. Still an edge, not a smear, but you can see it over a torch-lit floor.
- **FIX 4 — boss bar moved to the bottom** of the frame (souls convention). Nothing covers the arena.
- **FIX 5 — corner framing**: the aim-point clamp went from 4.2 m to **3.0 m** off each side wall,
  so a knight in a corner stays near the centre of the frame instead of pinned to its edge.
- **The totem's mend was flooding the room green** (a radius-7 flash over the whole arena). The
  pulse is local now; the field ring, the "+2" floats and the hint line carry the read instead.
- **Chainmaul value pass**: the first build rendered as a pale lilac marshmallow (metalness under
  the room environment lifts mid-grey to the brightest value in the room). Iron is 0x3c3a46 at
  metalness 0.42 now — it reads as dark iron with an amber visor.
- **Select screen** tightened (grid gap 6 -> 4, footer padding) so all five rows plus the endless
  card fit a 720 px window without the footer eating the last row.

### Verified headlessly
menu, select (24 cards + endless), depth 1 at rest/moving/slashing, depth 5 (bottom boss bar),
depth 17, depth 20, depths 21-24 including a rail lane and a live HOOKED, autopilot runs on 21/24,
mimic/boss/dark routes. **Zero console errors on every route.**

## What is still weak (honest, for round 19)
- **THE NEW FOES HAVE NOT BEEN PLAYTESTED BY A HUMAN.** The rail bolt at speed 19 across a 22 m room
  gives ~0.6 s of reaction from the moment the lane lights; the hook's follow-up smash may be too
  punishing together with a pack. Both need a difficulty pass, and nobody has cleared depth 21-24 by
  hand yet.
- **THE TOTEM'S GREEN IS LOUD.** The mend flash (radius 7) and the field ring are the most saturated
  thing in the crypt; on the moss biomes it competes with the palette. Needs toning to the biome.
- **THE FLOOR IS STILL ONE TILING** (weakness 6, untouched): no wear paths, no large-scale variation,
  no wet sheen. Biggest remaining flatness in the frame.
- **STILL NO AIR** (weakness 7): no dust motes in the torch beams, no haze, no god rays.
- **FOES ARE STILL UNTEXTURED SOLIDS** (weakness 2): the three new ones are better-shaped but the
  same flat-colour problem applies to all 20 families. A shared grime/roughness map is the fix and
  nobody has done it.
- **THE PARAPET IS STILL A CANVAS** (weakness 9), and **THERE ARE STILL NO DIFFICULTY OPTIONS, NO
  TOUCH OR GAMEPAD** (weakness 10).
- **HEALTH NUMBERS ARE STILL UNTUNED BY HAND** — the bot never misses, so every curve in the game is
  a guess. A bot that misses would be the cheapest way to start fixing that.
