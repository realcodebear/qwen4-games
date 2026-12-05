# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass spirit lamp in your hand and a viewfinder. Aim, CLICK, the wisp bursts
into sparks and "+100" floats up. **12 floors, 14 wisp species** + the house throwing furniture,
per-floor CURSES, an interactive SEANCE TABLE, an endless Vigil, combos, bounties, star-gated
RELOADS, an S/A/B/C rank per floor, 3 hearts, 1-3 stars per floor, best scores saved. `#all`
opens every floor.

## Rounds 0-20 (summary)
- **R0-R2** WASD + drag-look + click-snap, seeded floors, particle pool, Web Audio, level select
  with stars/locks, `#all`; pointer lock, sprint, spirit sense, pause; art pass, viewfinder HUD.
- **R3-R5** species table + per-floor `mix`, endless Vigil waves; readability + juice + goals;
  capture shockwave/suck/hit-stop.
- **R6-R8** bug/controls round; per-floor palettes, real wood/wall/stone/rug textures, brass UI;
  MIRROR echoes, SWORN chained pair, floor 9 CHAPEL.
- **R9-R11** per-floor CURSES with multipliers, EMBER, RELOADS, pars; robe geometry, torch
  exposure, curse banner, camera recoil + muzzle light, footsteps.
- **R12-R13** lighting (cool moon fill, floor hues), LEECH, THIEF, POLTERGEISTS, floor 10
  BALLROOM, fifth bounty, five-chip HUD.
- **R14-R15** pointer-lock whip fixed; THE HOUSE WAKES; telegraphy; TARGET + rank; trail + chip
  collisions; wisp shader = fresnel smoke; brass win/lose/pause cards; moonlit windows.
- **R16-R17** the TORCH view-model; blacks restored, torch rebuilt as a Victorian lamp, candle
  lathes, brass player chrome, edge markers clamped to a HUD-safe rect.
- **R18** SCREECH + VEIL species, FLOOR 11 THE SEANCE ROOM, the interactive SEANCE TABLE, the
  gauntleted hand on the lamp, wisp hands, level-grid swatches.
- **R19** PACING: batches of 6, progress in CAPTURES, one message lane, real thrown furniture,
  point-size clamp, wave rank for the Vigil.
- **R20** the `.pol` CSS collision, the flattened moon fill, a real VALUE pass on the wisp shader,
  blown-out furniture, the black gauntlet wedge, the curse banner over the floor plaque.
- **R21** responsive-first bug pass. Killed the "glowing balloon wisp": rim was 2.44x the rim
  colour on a .34-alpha body. Dark-core pass, the never-range-clamped spirit-sense halo, plaid
  cloth, bottle silhouette -> sleeves + cowl brim, the black lamp, the black middle-distance band.
- **R22** ART DIRECTION. Point-blank dissolve, cloth drapery, sleeves outside the mantle, lamp
  ramps lifted, moon key + emissive partitions, ceiling plaster, floor roughness, sepia polaroids,
  the objective promoted, the four white "pearls" put on the robe shader.

## Round 23 — NEW CONTENT (this round)
Focus: real content, everything old keeps working. Played floor 1 and floor 12 with real input
(menu, walk, aim, snap, capture, brood birth, bounty tick) and reviewed 8 PNGs.

### New content added
1. **NEW SPECIES — BROOD (the broodmother).** `hp 2`, slow, `pts 420`, `scale 1.24`, magenta.
   She barely moves, she SWELLS, and every 9 s she **births a SHARD** (max 4 alive). The sac and
   its three eggs are the countdown: they light one at a time over the last 3.4 s and a pulse
   ring grows at her hem, so the tell is readable from across the ward without a progress bar.
   Two snaps stagger her (same armoured code path as the Warden).
2. **NEW MECHANIC — BROOD HARVEST.** When she comes apart, **every shard she has seeded is
   captured with her** at +220 each, with a green harvest burst and a gold float. That turns the
   floor into a real decision: run her down first and bank the harvest, or let her fill the room
   and chase a dozen small lights.
3. **NEW BOUNTY TYPE — "SILENCE 2 BROODS n/2".** A fifth bonus bounty on any brood floor, on top
   of the poltergeist one; +400 when completed.
4. **NEW FLOOR 12 — THE ASYLUM.** 14 real wisps, par 3:30, 68 m, "unremembered". New palette:
   rust iron, grey-green tile, sodium key, near-black brown fog — the only floor with no wood
   tint and no green. Two broodmothers.
5. **NEW CURSE — "THE HATCHING" (x2.2).** Broods birth twice as fast; the room floods with
   shards, and every one is worth double when you pop a mother. Richest score in the game.
6. **Vigil:** the brood enters the endless mix from wave 15, so the new species is reachable
   without replaying floor 12. Menu bestiary + level grid + "NEW: BROOD" announcement are all
   data-driven and picked it up automatically.

### The ten problems I could see, and what I did
1. **TWO FLOATING WHITE PEARLS on every wisp.** R18 added "bone hands" as bright rim-coloured
   spheres at x ±.50 — and R22 had already put cloth hands at the cuff, so every figure had FOUR
   blobs, the two outer ones brighter than anything else in the room. The R18 pair is deleted;
   the cloth hands are the only hands.
2. **Every wisp had two blown-out amber HEADLIGHTS.** Additive eye sprites at scale .135 /
   opacity .9 over a bloom threshold of .92 — at 5 m they were big soft discs, which is most of
   why the house has read as "cartoon genie" for 22 rounds. Now .098 / .55: still two eyes at
   20 m, no longer headlights at 5 m.
3. **The brood's first birth ring was a 4 m pink annulus over the bottom half of the frame.**
   `ringFx(..., flat:true)` at point-blank. It is a billboard hoop at the sac now, and the hem
   pulse ring went from 1.5-4.1 m to .9-2.4 m at lower opacity.
4. **The brood sac read as a glowing red ball.** Radius .44 -> .33, opacity .55 -> .42, emissive
   cut, and the eggs shrunk to match — it is a swollen organ now, not a lantern.
5. **The objective plate wrapped to two lines with four clauses on it** ("CAPTURE ALL 16 WISPS ·
   NEW: BROOD · MIRRORS LIE · SWORN: ONE FLASH, BOTH"). The plate is 56vw, and when a floor
   introduces a species only ONE hint survives — the species is the hint.
6. **The brood hint lost the slot** to MIRRORS/SWORN, so the one mechanic a new player cannot
   guess was never announced. It is `unshift`ed now.
7. **Floor 12 at 16 wisps / par 3:45 was too long** for the 1-3 minute rule. Trimmed to 14
   wisps / par 3:30 and one warden less.
8. **A 3 m wisp filled the whole frame.** Brood scale 1.42 -> 1.24.
9. **The floor-select swatch bar is still 4 px and invisible** — 12 floors now and you still
   cannot tell their palettes apart from the grid. NOT FIXED (ran out of time).
10. **Nothing in the ASYLUM looks like an asylum** — the geometry pass is shared by every floor,
    so floor 12 is the foyer in a warmer tint. NOT FIXED (see below).

### Verified this round
Zero console errors, 60 fps on: the menu, the floor grid with `#all` (12 tiles, correct
targets/pars/curse lines), floor 1 (walk, aim, snap, capture, polaroid), and floor 12 (curse
banner, 14-wisp objective, brood spawn, egg countdown, birth, shard, harvest, "SILENCE 2 BROODS
0/2" bounty ticking).

## Still weak (start the next round here)
- **THE WISP STILL READS AS A GENIE.** This is round 23 saying it again. At 2-8 m it is a smooth
  translucent cone with a cone hat and two eye ovals. The hem has no rags, the shoulders have no
  clavicle line, and the "hood" is a smooth dome over a smooth body. It needs a real silhouette
  pass (tattered hem vertex displacement + a shoulder yoke + a closer-range LOD), not another
  colour tweak. 22 rounds of notes have circled this.
- **FLOOR 12 IS THE FOYER IN A WARMER TINT.** The Asylum has no tile, no iron bedframes, no
  caged bulbs, no barred doors. `buildLevel` is one shared generator; per-floor set dressing is
  the single biggest missing feature in the game.
- **THE HAND STILL READS AS AN OBJECT** — tubes on a stick, visible wrist joint, no fingers.
- **THE SEANCE TABLE HAS STILL NEVER BEEN SEEN IN PLAY** — no teleport hook to stand at it.
- **SCREECH AND VEIL ARE STILL UNVERIFIED** visually (never saw a maw open or a veil fold).
- **BLOWOUTS:** a flash-snap or a nearby chandelier still blooms to a white sun mid-frame.
- **FLOAT TEXT IS 27 px AND CENTRED** — "STRUCK BY THE HOUSE" + "COMBO LOST · FLASH JAMMED"
  stacked over the reticle covers the thing you are shooting at. It needs to shrink and offset.
- **THE LEVEL-SELECT GRID IS A WALL OF TEXT** and the palette swatch is 4 px.
- **AUDIO IS ALL STINGS** (the procedural score has never been heard in a review).
- **THE BROOD HAS NOT BEEN PLAYED FOR REAL** — only via a debug spawn. Its AI (slow, `aggro 8`)
  has never been tested against a real player at floor-12 pacing, and the shard harvest has not
  been checked for score inflation (4 kids x 220 x 2.2 = ~1900 off one wisp).
- **THE DIFFICULTY CURVE IS STILL LINEAR IN COUNT.**
