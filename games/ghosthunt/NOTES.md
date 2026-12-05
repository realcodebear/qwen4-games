# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass spirit lamp in your hand and a viewfinder. Aim, CLICK, the wisp bursts
into sparks and "+100" floats up. **12 floors, 14 wisp species** + the house throwing furniture,
per-floor CURSES, an interactive SEANCE TABLE, an endless Vigil, combos, bounties, the SPIRIT STORM,
star-gated RELOADS, an S/A/B/C rank per floor, 3 hearts, 1-3 stars per floor, best scores saved.
`#all` opens every floor.

## Rounds 0-21 (summary)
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

## Round 24 — FUN AND DEPTH (this round)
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

### The ten problems I could see, and what I did
1. **THE WISP WAS A CARTOON GENIE — round 23's headline problem.** The cowl profile ran to a single
   point at the crown, so every wisp wore a CONE HAT. The profile is now a blunt rounded dome that
   leans back and flares wider over the shoulders, and the cowl/brim/rim shells were re-scaled and
   re-positioned to match. It reads as a hood, not a party hat, at 5-20 m.
2. **THE FACE WAS TWO BIG ROUND AMBER ORBS** — the universal "friendly owl" read. They are narrow
   **slanted slits** now (mesh .92x.24 plus a rotated additive slit sprite), with a black BROW
   wedge above them for a shadow line. Menacing at every distance, still two lights at 20 m.
3. **THE HEM WAS A PERFECT CIRCLE.** A lathe hem is the strongest "smooth blob" cue in the model.
   Three frequencies of rip now cut the bottom third into ragged notches, pulled slightly inward as
   well as up, so the silhouette has real tears in it.
4. **FLOAT TEXT WAS 27 px, CENTRED, OVER THE RETICLE.** It is 18 px now and lives in a fixed column
   176 px to the RIGHT of the crosshair, stacking upward; the combo counter moved down and shrank to
   17 px. Nothing prints over the thing you are shooting at any more.
5. **THE FLOOR-SELECT GRID WAS A WALL OF TEXT** and the palette swatch was a 4 px hairline. It is a
   **30 px colour banner** with the floor number and name printed on it, the redundant species line
   is gone (it is the card tooltip now), and the twelve floors are instantly distinguishable.
6. **THE MENU NEVER TAUGHT THE STORM** — added to the how-to, the pause card and the lose tip.
7. **THE HOW-TO GREW INTO FIVE LINES** when I added the storm line, pushing the buttons down the
   screen. Condensed back to four.
8. **NO REWARD FOR USING THE NEW MECHANIC** — bounty + win-card bonus + "storms fired" stat.
9. **THE EYES WERE PAINTED OUT BY THE BROW** (same renderOrder, added later). The brow is renderOrder
   7 now and sits 2 cm higher; the slits read at 8 m.
10. **NO DEBUG HOOK FOR THE STORM**, so it could not be tested. `window.__storm(fill)` and
    `window.__end(win)` added next to `__brood`.

### Verified this round
Zero console errors on: the menu, `#all` floor grid (12 colour banners), floor 1 (walk, aim, snap,
capture, combo, bounty toast, polaroids), the storm (meter fill, F, tint, lit wisps, slow wisps,
double points, bounty tick, win-card line), the win panel and the lose panel, and floors 4, 9, 12.

## Still weak (start the next round here)
- **FLOOR 12 IS STILL THE FOYER IN A WARMER TINT — round 24 confirms it on screen.** I shot the
  Asylum: same wooden pillars, same props, same chandeliers. `buildLevel` is ONE shared generator.
  Per-floor set dressing (asylum tile + iron bedframes + caged bulbs + barred doors; nursery cribs;
  cellar barrels; crypt sarcophagi; tower bells; ballroom dance floor) is still the single biggest
  missing feature in the game and I did not get to it.
- **THE HAND STILL READS AS AN OBJECT** — a brass tube on a stick, visible wrist joint, no fingers.
  Untouched this round.
- **POINT-BLANK IS STILL A PALE SHEET.** At 2.1 m a wisp fills a third of the frame; the dissolve
  completes at 3.05 m, which is too late. Push it to ~4.2 m and make the close figure a dark shape.
- **THE RED DANGER VIGNETTE WASHES THE WHOLE FRAME.** `danger` up to .30 of a full-screen
  `rgba(175,0,24,.85)` radial turns every mid-fight screenshot maroon. Cap it near .20 and push the
  inner stop out.
- **FLOAT TEXT COLLIDES WITH THE LEVEL TITLE CARD** ("THE FOYER" ghost text at 300 px) because the
  lane TOP is a fixed pixel guess. It should read the title card's opacity.
- **THE SEANCE TABLE HAS STILL NEVER BEEN SEEN IN PLAY** — no teleport hook to stand at it.
- **SCREECH AND VEIL ARE STILL UNVERIFIED** visually.
- **BLOWOUTS**: a flash-snap or a nearby chandelier still blooms to a white sun mid-frame.
- **THE STORM HAS NOT BEEN BALANCED.** +.13/capture means ~8 catches to fill; on a 4-wisp floor 1
  you may never see it. It needs a floor-size-scaled fill rate and a check that 7 s of half-speed
  is not simply "free win" on floor 12.
- **THE DIFFICULTY CURVE IS STILL LINEAR IN COUNT.** Floors differ by wisp count, speed and curse,
  but there is no escalation WITHIN a floor beyond `wakeTheHouse`. The storm is the first real
  intra-floor system; the next step is pressure that ramps (more spawns, faster births, the lamps
  going out) the longer a floor runs.
- **AUDIO IS ALL STINGS.** The procedural score (`musicTick`) has never been heard in a review.
