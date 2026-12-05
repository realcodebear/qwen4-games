# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass spirit lamp in your hand and a viewfinder. Aim, CLICK, the wisp bursts
into sparks and "+100" floats up. 11 floors, 13 wisp species + the house throwing furniture,
per-floor CURSES, an interactive SEANCE TABLE, an endless Vigil, combos, bounties, star-gated
RELOADS, an S/A/B/C rank per floor, 3 hearts, 1-3 stars per floor, best scores saved. `#all`
opens every floor.

## Rounds 0-17 (summary)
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
- **R16** the TORCH view-model built; the impossible volumetric cone deleted; guard band.
- **R17** art direction: blacks restored, torch rebuilt as a Victorian lamp, candle lathes, brass
  player chrome, edge markers clamped to a HUD-safe rect.
- **R18** SCREECH + VEIL species, FLOOR 11 THE SEANCE ROOM, the interactive SEANCE TABLE, the
  gauntleted hand on the lamp, wisp hands, level-grid swatches.

## Round 19 — PACING, ONE LANE, and the endless night (this round)
Focus was **fun and depth**: the floor did not pace itself, the HUD shouted four things at once,
and the endless night had no reward.

### The ten problems I could see, and what I did
1. **A 14-WISP FLOOR DUMPED EVERY WISP ON FRAME ONE.** The screen became a museum of coloured
   bottles along the wall, there was no reason to move, and the difficulty was a flat wall.
   **Fixed: THE FLOOR IS NOW PLAYED IN BATCHES** (`BATCH = 6`, `pendingMix` / `releaseBatch`).
   You clear the first six, the dark gives up the next six — every release gets a wail, a ring of
   spirit-light on each new hem, a spark burst, a bloom kick, camera shake and a gold callout
   ("THE DARK GIVES UP 6 MORE" / "THE LAST OF THEM COME OUT"). `floorTotal` keeps the HUD counter
   honest across batches.
2. **THE BATCH TRIGGER WAS "THE ROOM IS EMPTY", AND THAT SOFT-LOCKED THE FLOOR.** Mirror echoes,
   splitter shards and embers never die, so floor 11 stalled at 6/14 with eight wisps waiting in
   the dark. **Fixed:** the trigger is now `captured >= releasedReal` — progress is measured in
   CAPTURES, so a floor can never stall. Verified: 6 captured -> 10 live -> 9 captured.
3. **FOUR BANNERS COULD BE ON SCREEN AT ONCE** (INSIDE YOUR GUARD + INCOMING + the thief chip +
   AIM AT A WISP) on top of the objective line and the curse card. **Fixed: ONE MESSAGE LANE.**
   Guard > seance/leech > thief panic > incoming > hint; every other lane slot is forced to
   opacity 0 each frame.
4. **THE BOUNTY CHIPS WERE AN ORPHAN** — a centred row of loose pills under the objective line,
   wrapping to two rows on the big floors. **Fixed:** they live INSIDE the floor plaque now, as an
   ORDERS list (tick column, one row each, ellipsis on overflow). The whole top-centre belongs to
   the objective line and nothing else.
5. **THE HOUSE THREW A PLATE, A STICK AND A ROCK** — three unidentifiable shapes that read as
   flying cards. **Fixed:** it throws a CHAIR (seat, back, four legs, rung), a MIRROR (brass frame
   + double-sided glass + knob) and a CANDELABRUM (brass stem, three arms, three lit candles).
6. **A BURST AT YOUR FACE PAINTED THE SCREEN WITH 200 px STARS.** `gl_PointSize` was unclamped, so
   a poltergeist strike at point-blank covered the frame in giant sprites. **Fixed:** clamped to
   40 px.
7. **THE CURSE CARD LANDED ON TOP OF THE FLOAT TEXT.** **Fixed:** the wave/curse banner moved from
   26% to 14% of the screen height, clear of the objective line and the score floats.
8. **THE ENDLESS NIGHT STOPPED AT THIEF** — the two newest species could never be met unless you
   replayed floor 11. **Fixed:** SCREECH joins from wave 10, VEIL from wave 12.
9. **THE VIGIL HAD NO GRADE AND NO RECORD OF DEPTH.** A good run and a disaster both said
   "wave 7". **Fixed:** a wave rank (S 20+ / A 14+ / B 9+ / C), the deepest wave is saved and
   shown on the lose card and on the menu beside the best score.
10. **THE CAPTURED POLAROID SHELF GREW TO NINE CARDS** and ran into the middle of the screen over
    the message lane. **Fixed:** it keeps the last six.

### Verified this round
Zero console errors on: menu, floor 1 play (walk / aim / snap / capture), floor 10 with three
poltergeists in the air, floor 11 batch staging across two batches with the house-wakes banner,
the win card (S rank, 3 stars) and the lose card. 8 screenshots read.

## Still weak (start the next round here)
- **THE ROOM IS STILL A STAGE IN A VOID.** The far wall dissolves into fog on the left half of
  every floor and the middle 20 m is bare boards with paper-scrap clutter on it. Floor 10's left
  half is still too dark. This is now the single biggest visual weakness.
- **THE WISP AT 3-5 m IS STILL A PALE BALLOON.** The shader has folds, a tattered hem and
  striations, but at close range the density floor is so high the value goes flat and the
  silhouette is lost. It needs a VALUE pass (darker cloth, brighter rim), not more shape.
- **THE HAND IS STILL A DARK BLOB** — R18's gauntlet reads as a silhouette and the sleeve is a
  large black wedge in the bottom-right corner of every frame.
- **THE SEANCE TABLE HAS STILL NEVER BEEN SEEN IN PLAY.** There is no `#sei` hook, so nobody can
  even shoot it. Add a real teleport hook, then dress the table (cloth, skull, a real board) — it
  is still four candles on a cylinder.
- **SCREECH AND VEIL ARE STILL UNVERIFIED.** They are on floor 11 and now in the Vigil, but I have
  not seen a maw open, a white-out or a veil fold. The scream may still be too punishing.
- **THE FLOOR CLUTTER READS AS LITTER.** Hundreds of small flat quads lie on the boards near the
  spawn; they need volume or there need to be far fewer of them.
- **NO NEW REWARD STRUCTURE.** Stars gate three reloads and that is all: nothing unlocks at
  15/25/33 stars, no species medals, no run challenge.
- **AUDIO IS STILL ALL STINGS.** The procedural score has never been touched, the batch release
  and the veil fold reuse generic wails, and nothing changes musically when the house wakes.
- **THE DIFFICULTY CURVE IS STILL LINEAR IN COUNT.** Batches fixed the pacing but every floor is
  still "more of the same, slightly faster". Two floors need a genuinely different rule (a timed
  hunt, a dark-only hunt, wisps that only move in pairs).
- **TEST HOOKS STILL FIGHT THE LOOP** (the loop rewrites yaw/pitch every frame), so tuning a new
  mechanic still means editing and re-shooting.
