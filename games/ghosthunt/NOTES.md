# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass spirit lamp in your hand and a viewfinder. Aim, CLICK, the wisp bursts
into sparks and "+100" floats up. **12 floors, 14 wisp species** + the house throwing furniture,
per-floor CURSES, an interactive SEANCE TABLE, an endless Vigil, combos, bounties, the SPIRIT STORM,
star-gated RELOADS, an S/A/B/C rank per floor, 3 hearts, 1-3 stars per floor, best scores saved.
`#all` opens every floor.

## Rounds 0-21 (summary — all still in the build)
- **R0-R5** WASD + drag-look + click-snap, seeded floors, particle pool, Web Audio, level select
  with stars/locks, `#all`; pointer lock, sprint, spirit sense, pause; species table + endless Vigil.
- **R6-R11** per-floor palettes, real wood/wall/stone/rug textures, brass UI; MIRROR echoes, SWORN
  chained pair, floor 9 CHAPEL; per-floor CURSES with multipliers, EMBER, RELOADS, pars, robe
  geometry, torch exposure, camera recoil + muzzle light, footsteps.
- **R12-R15** cool moon fill, LEECH, THIEF, POLTERGEISTS, floor 10 BALLROOM, fifth bounty,
  pointer-lock whip fixed; THE HOUSE WAKES; telegraphy; TARGET + rank; brass win/lose/pause cards.
- **R16-R21** the TORCH view-model + gauntleted hand; `.pol` CSS collision; a real VALUE pass on
  the wisp shader; responsive-first bug pass; killed the "glowing balloon wisp" rim.

## R22-R23 (summary)
- **R22 ART DIRECTION**: point-blank dissolve, cloth drapery, lamp ramps, moon key + emissive
  partitions, ceiling plaster, sepia polaroids, the objective promoted, the four white "pearls"
  put on the robe shader.
- **R23 NEW CONTENT**: BROODMOTHER (swells, births SHARDs on an egg countdown), BROOD HARVEST
  (every seeded shard captured with her at +220), a "SILENCE n BROODS" bounty, FLOOR 12 THE ASYLUM,
  the "THE HATCHING" x2.2 curse, brood in the Vigil mix from wave 15.

## Round 24 — FUN AND DEPTH (summary)
Focus was the SPIRIT STORM (`F`: frenzy meter, 7 s of half-speed wisps, lit house, double points,
bounty + win-card bonus) and the silhouette pass: blunt dome cowl instead of a cone hat, slanted eye
slits with a brow wedge, a torn three-frequency hem, float text moved off the reticle, 30 px floor
banners on the level cards, and `window.__storm()/__end()` test hooks.
Focus: a real reason to keep chaining instead of pottering, plus the silhouette pass that 22 rounds
of notes kept asking for. Played menu, floor 1, floor 4/9/12, win panel, lose panel; 10 PNGs read.

### New mechanic — THE SPIRIT STORM (`F`)
1. **A FRENZY METER** under the flash bar. Every capture feeds it (+.13 for a wisp, more for a
   heavy species); it **bleeds away at .05/s** while you hunt nothing, so it is a clock you are
   playing against, not a resource you sit on.
2. **At full, press F**: 7 s where (a) every living wisp carries its spirit-sense halo — the whole
   house is lit for you, (b) wisps move at **half speed** (ghost `dt` is scaled, your flash still
   recharges in real time), (c) **every point is doubled**, (d) a blue screen tint, a ring, a burst,
   a bloom kick, hit-stop and a two-note sting. It ends with a chime and the tint fades.
3. **It is rewarded, not just felt**: firing one completes a new bonus bounty "FIRE A SPIRIT STORM"
   (+250) and the win card pays a **storm bonus of +150 each** and prints "storms fired".
4. Wired into the menu how-to, the pause card and the lose-screen tip so it is actually taught.

### What it changed
Silhouette pass: blunt dome cowl (no more cone hat), slanted eye slits + a brow wedge, a torn
three-frequency hem; float text moved off the reticle into a right-hand column; 30 px floor banners
on the level cards; the storm taught in the how-to, pause card and lose tip; `__storm()/__end()`.

## Round 25 — FULL-PLAYTHROUGH POLISH (this round)
Focus: play it start-to-finish (menu → floor → storm → pause → win → lose → restart), read 18 PNGs
like a hostile reviewer, and fix every rough edge that is visible in the first ten seconds.

### The ten worst things I could see, and what I did
1. **THE VIEW-MODEL WAS A BRASS TRUMPET.** The searchlight's wide reflector bell points AWAY from
   the player, so 25 rounds of screenshots showed the *outside of a cone* wedged in the corner —
   the single most-looked-at object in the game read as junk. **Rebuilt it as a SPIRIT LANTERN**:
   brass cap + vent hoop + hanging ring, a barrelled glass chimney with a painted warm gradient and
   a specular streak, a cage of four bars and two hoops, an oil reservoir with a fill knob, a walnut
   rod running down into a gloved fist, brass cuff and a coat sleeve that leaves the frame. The
   flame cone + two additive glows inside the glass ARE the flash meter (they gutter and dim while
   the shutter recharges). Re-placed at (.352,-.292,-.80) scale .80, yaw .30.
2. **THE BOTTOM OF THE HUD WAS A PILE-UP.** The tutorial hint (bottom 76) and the storm meter
   (bottom 74) printed on top of each other, and "COMBO x3" was pinned at +182 px right of the
   reticle — exactly on the lamp. Hint moved to bottom 112, combo moved to the EMPTY left side
   (right: 50%+108 px, text-align right). No two strings share a line any more.
3. **THE FLOOR-12 OBJECTIVE RAN UNDER THE HUD.** At max-width 56vw the asylum objective slid beneath
   the floor plaque and clipped "SCORE 0". Now 43vw / 13.5 px and it wraps to two clean lines.
4. **EVERY ORDER ON THE HUD READ AS "o CLEAR THE FLOOR".** The tick column was a 10 px `○`. It is a
   drawn 9 px CSS box now (empty / filled with a tick / red for lost), and the row is a flex line.
5. **GEORGIA'S OLD-STYLE FIGURES MADE EVERY ZERO AN "o"** — "SCORE o", "0:01", "BEST COMBO xo",
   "best score o". Every numeric readout (HUD, cards, level cards, menu footer) is now set in a
   lining-figure serif with `tabular-nums`, so the score does not jitter as it climbs.
6. **THE DANGER VIGNETTE TURNED EVERY FIGHT MAROON.** Two stacked full-screen red radials
   (`#vignette` .30, `#guardedge` .50) started at 38%/34% of the frame, so the middle of the screen
   was red too and the room was unreadable exactly when you most need to see it. Both inner stops
   pushed to 52-54%, rims weakened, JS opacities cut ~40%. It is a red RIM now, not a red filter.
7. **THE WISP WAS A BLUE GUMMY TOY.** Saturated cyan body at full opacity against an amber mansion.
   The standard wisp palette is pulled a third towards slate (`0x2e7fb0`→`0x27597e`, cooler aura,
   darker hood) so it reads as a cold spirit in a warm house instead of a toy.
8. **THE STORM AND ANY NEAR WISP BLOWED OUT TO A WHITE EGG.** The 3.1-unit additive vapour aura was
   at full strength from 1.9 m, and the storm forces it on for every wisp at once — the worst
   blowout in the game. Fade now starts at 3.4 m, the sprite is 2.5 units, the storm halo is a
   third weaker. Wisps read as hooded figures with halos again.
9. **THE CAPTURE FX WAS A FLOATING BLUE TYRE AND A 3.9 m PALE ELLIPSE** that sat on the floorboards
   long after the burst. Both smaller and faster-fading.
10. **THE HAND WAS THE SECOND-BRIGHTEST THING IN FRAME** (a pale plastic hook) after the fix in #1 —
    the glove/cuff/sleeve ramps were re-valued twice (too dark, then a stop back up) so it sits
    BEHIND the lamp in value.

### Verified this round
Zero console errors on: the menu, the `#all` floor grid, floor 1 (walk, aim, snap, capture, combo,
bounty tick, polaroid filmstrip), the storm (meter, tint, lit wisps, half speed), the point-blank
warning, the pause card, the win card and the lose card, and floor 12 with 8 bounties on the HUD.

## Still weak (start the next round here)
- **THE ROOM IS STILL TOO DARK TO READ.** This is now the number-one problem. Half the frame is
  near-black; the middle distance is a hard black band; the ceiling is a flat dead grid across the
  top quarter. The light rig has been re-tuned nine rounds running and every "more light" attempt
  has been walked back, so the fix is probably NOT more lamps — it is (a) a value pass on the
  floor/wall textures (they are near-black albedo), (b) shortening the room or dropping the camera
  pitch so the ceiling stops eating 25% of the frame, and (c) more practical lights placed along
  the walls rather than a global lift.
- **FLOOR 12 IS STILL THE FOYER IN A WARMER TINT.** `buildLevel` is ONE shared generator; the asylum
  is the same pillars, props and chandeliers with white partitions. Per-floor set dressing
  (asylum tile + iron bedframes + caged bulbs; nursery cribs; cellar barrels; crypt sarcophagi;
  tower bells; ballroom dance floor) is still the biggest missing feature in the game.
- **THE LANTERN HAND IS STILL A SHAPE, NOT A HAND.** Four capsule fingers read as a lumpy mitt from
  this angle and the wrist joint is visible. Next step: model the fist as one extruded silhouette
  with knuckle bumps, or hide the wrist behind the cuff.
- **POINT-BLANK IS STILL A PALE SHEET.** Under ~2 m the wisp is a flat dark-blue sheet with two
  eyes; the dissolve completes at 3.05 m, too late. Push it to ~4.2 m and make the close figure a
  dark shape you barely see.
- **FLOAT TEXT STILL COLLIDES WITH THE LEVEL TITLE CARD** (fixed pixel lane TOP, should read the
  title card's opacity), and the storm banner ("SPIRIT STORM" / "THE HOUSE IS LIT") floats in the
  dead ceiling zone at low contrast.
- **THE SEANCE TABLE HAS NEVER BEEN SEEN IN PLAY** — still no teleport hook to stand at it.
- **SCREECH AND VEIL ARE STILL UNVERIFIED** visually.
- **THE STORM IS UNBALANCED.** +.13/capture ≈ 8 catches to fill, which on a 4-wisp floor 1 you may
  never reach; on floor 12 seven seconds of half speed may be a free win. It needs a
  floor-size-scaled fill rate.
- **THE DIFFICULTY CURVE IS STILL LINEAR IN COUNT** — no escalation WITHIN a floor beyond
  `wakeTheHouse`; no pressure ramp (more spawns, faster births, lamps going out) as a floor runs.
- **THE LEVEL-SELECT BANNERS ARE STILL BARELY COLOURED** — R24's "30 px banner" renders as a dark
  gradient strip, so the twelve cards still read as near-identical.
- **AUDIO IS ALL STINGS.** The procedural score (`musicTick`) has never been heard in a review.
