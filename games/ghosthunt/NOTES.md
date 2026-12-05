# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass spirit lamp in your hand and a viewfinder. Aim, CLICK, the wisp bursts
into sparks and "+100" floats up. 11 floors, 13 wisp species + the house throwing furniture,
per-floor CURSES, an interactive SEANCE TABLE, an endless Vigil, combos, bounties, star-gated
RELOADS, an S/A/B/C rank per floor, 3 hearts, 1-3 stars per floor, best scores saved. `#all`
opens every floor, `#sei` drops you at the seance table.

## Rounds 0-15 (summary)
- **R0-R2** WASD + drag-look + click-snap, seeded floors, particle pool, Web Audio, level select
  with stars/locks, `#all`; pointer lock, sprint, spirit sense, pause; art pass, viewfinder HUD.
- **R3-R5** species table + per-floor `mix`, endless Vigil waves; readability + juice + goals;
  capture shockwave/suck/hit-stop.
- **R6-R8** bug/controls round; per-floor palettes, real wood/wall/stone/rug textures, brass UI;
  MIRROR echoes, SWORN chained pair, floor 9 CHAPEL.
- **R9-R11** per-floor CURSES with multipliers, EMBER, RELOADS, pars; robe geometry, torch
  exposure, curse banner, camera recoil + muzzle light, footsteps.
- **R12** lighting: cool moon fill, per-floor floor hue/sheen, rug textures at their own aspect.
- **R13** LEECH, THIEF, POLTERGEISTS, floor 10 BALLROOM, fifth bounty, five-chip HUD.
- **R14** pointer-lock whip fixed; floor grid scrolls; THE HOUSE WAKES; telegraphy; reload
  identities; TARGET + rank; trail + chip collisions.
- **R15** wisp shader = fresnel smoke; win/lose/pause brass CARDS; moonlit windows.
- **R16** the TORCH view-model was built; the impossible volumetric cone deleted; presence glow
  cut; guard band; reticle/lock bracket de-conflicted.
- **R17** art direction: the game had NO BLACKS (fog/amb/sky pulled to near-black), the torch was
  rebuilt as a Victorian lamp, the orange sun on the reticle was moved to the torch side, candle
  flames are lathes not eggs, rugs/floor desaturated, all player chrome is brass now, win/lose
  cards are brass plaques, edge markers clamped to a HUD-safe rect, moon rim strengthened.

---

## Round 18 — NEW CONTENT + the ten worst things I could see (this round)
Focus was **new content**: two new species with real mechanics, a whole new floor, and the first
INTERACTIVE object in the game.

### The ten problems, and what I did
1. **THE LAMP WAS A TELESCOPE HELD BY NOBODY.** It sat at z -.72 / scale .72, covered a fifth of
   the frame, and nothing was holding it. **Fixed:** it is tucked into the corner (z -.84,
   scale .62) and a **gauntleted hand** now grips it — palm block, four finger capsules, a thumb
   over the top, a brass wrist cuff and a coat sleeve that runs out of the bottom-right corner.
2. **THE WISPS HAD SLEEVES THAT ENDED IN NOTHING** — at 4-6 m they were still glass vases.
   **Fixed:** every species now has two pale bone HANDS at the sleeve line; the silhouette reads
   as a figure with arms at 6 m for the first time.
3. **TWO NEW SPECIES WERE MISSING FROM A GAME WITH 11 FLOORS.** Added **SCREECH** (a maw with a
   hot throat and six bone spikes: every 7.5 s it screams, the room whites out, your flash jams
   for 0.9 s, and every other wisp in the house answers and charges you) and **VEIL** (a shroud +
   porcelain mask: keep it out of your beam and it drifts in; look at it for 2.2 s and it folds
   away across the room — you have to corner it). Both have their own geometry, VFX, sounds and
   telegraphs (a growing ring at the hem / an opacity flicker while you watch it).
4. **NO NEW FLOOR AND NO NEW MECHANIC.** Added **FLOOR 11 — THE SEANCE ROOM**: its own theme
   (spirit-green on black walnut), its own curse **THE OTHER SIDE** (veils fold twice as fast,
   score x2), 14 wisps including the two new species.
5. **THE PLAYER COULD ONLY EVER REACT.** Added the **SEANCE TABLE** (floors 6+ and floor 11): a
   round oak table, planchette, four candles and a salt circle. Walk close, the HUD calls
   "PRESS E", and **E opens the circle on purpose**: +400, three bonus shards materialise in the
   salt, and THE HOUSE WAKES. Greed is the mechanic; the table breathes and lights the room
   differently before and after it is used.
6. **THE OBJECTIVE LINE WRAPPED TO THREE LINES** on the 14-wisp floors and pushed the bounty
   chips down onto the room. **Fixed:** the hint list is capped at the two sharpest items and the
   seance is called out first.
7. **THE LEVEL GRID COULD NOT HOLD ELEVEN FLOORS** — card 11 was half under the Back button.
   **Fixed:** plaques are narrower (six a row, two full rows) and every card now wears a **swatch
   of its own floor's key-light colour**, so a locked card is no longer identical to another.
8. **THE HEARTS WERE CARTOON PINK AND THE SPIRIT-SENSE EYES VIOLET** — the last two off-palette
   pieces of player chrome. **Fixed:** oxblood enamel hearts with a brass rim, candle-amber eyes.
9. **THE MENU DID NOT KNOW THE GAME HAD CHANGED.** The species legend now lists SCREECH, VEIL and
   the SEANCE row, so a new player learns the new content from the menu.
10. **`redPulse` WAS WRITTEN IN FIVE PLACES AND READ NOWHERE** — dead code from R13. The screech
    white-out is now a real driven overlay (`#scflash`) instead of another unused variable.

### Verified this round
Zero console errors on: menu, floors grid (11 cards, 2 rows), floor 1 play (walk, aim, snap),
floor 11 SEANCE ROOM with 14 wisps + the two new species + the curse banner + 2-line objective.
15 screenshots reviewed this round.

## Still weak (start the next round here)
- **THE HAND IS A DARK BLOB.** The fist reads at a glance but the fingers/cuff are one silhouette;
  it needs a lighter leather value and a rim light so the knuckles read.
- **THE SCREECH AND VEIL HAVE NEVER BEEN SEEN IN PLAY.** They are on floor 11 and in the mix, but
  I could not walk to one in the time left — the maw animation, the white-out and the veil fold
  are UNTESTED visually. Next round: verify, then tune (the scream may be too punishing).
- **THE SEANCE TABLE IS UNVERIFIED IN PLAY** for the same reason (`#sei` only places you at it on
  the floor you start; I never got a shot of the table itself). Its geometry is simple cylinders —
  it will look like furniture props until it gets a cloth, a skull and a real board.
- **THE WISP IS STILL A BLUE BALLOON AT 3-5 m.** Hands help; the robe is still a smooth surface.
  The cloth pass (folds, tattered hem, sleeve cuffs) is now FIVE rounds owed.
- **THE FLOOR 10 BALLROOM IS STILL TOO DARK** on its left half; it needs its own treatment.
- **POLTERGEIST PROJECTILES ARE STILL FLAT CARDS**, not a chair / a mirror / a candelabra.
- **THE BOUNTY CHIP ROW IS AN ORPHAN** floating under the objective line, attached to nothing.
- **THE CENTER-SCREEN TEXT PILE-UP** is only half fixed: title card + curse banner + objective +
  float text can still all be up at once. One prioritised lane is the real fix.
- **THE VIGIL HAS NO RANK, NO PER-WAVE BEST, NOTHING UNLOCKED**, and it still uses floor 3's mix,
  so the two new species never appear in endless mode.
- **No audio for the veil fold or the seance ritual** beyond re-used stings; the music has never
  been touched.
- **The loop rewrites every value a test hook sets**, so tuning still means editing and re-shooting.
