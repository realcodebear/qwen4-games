# IRON HORSE — train-top heist

## Pitch
Bandit rider sprinting the tops of a freight train through a canyon. One run = one level:
weave across the cars, jump hurdles/tanks/torn decks, slide under pipes, dodge crates,
steam vents and drums, time the swinging wrecks, jump the gun-car burst, punch or stomp
bandits, hunt the WANTED riders, spend ADRENALINE, hit the loot quota, beat the three
score gates, reach the green gate. 3 hearts, 3 stars, a rank letter, a time medal, best
score in localStorage, 5 rider outfits, 19 runs + endless LONG HAUL, level select,
`#all` / `#lvlN` / `#win` / `#lose` / `#lvlN+kind` / `#adr`, `window.DBG` / `window.__dbg()`.

## Architecture
Treadmill rig: train + cars static in world space, player runs +z, scenery scrolls back.
Cars stream 230 m ahead and cull behind; each car owns `obs`, `items`, `bands`, `drums`,
`vents`, `swings`, `guns`, `rot`, an optional `slick`, `ground` and `lip` (`groundAt(z,x)`).
Pooled Points particles + rings, pooled bullets/bombs/grenades, Web Audio sfx + wind bed +
wheel clacks + music bed, chase camera, composer, per-level `PALS[]`. World spans
Z0=-300..Z1=3050 and the whole gorge is STATIC in world space. `DBG.auto(on,level)` is a
real bot player; `auto:<ms>,<lvl>,<every>` in shot.mjs walks a consist and shoots.

## OLD ROUNDS (compressed)
- R1-R5: camera, NaN vx, squash/stretch; canyon/river/sky/art pass; car kinds, SHARPSHOOTER,
  6 runs, endless LONG HAUL; HURDLE/STACK/VENT, NEAR MISS + bullet-time, live star gates.
- R6-R9: legibility, dust-chase sign, slide, camera rig; art direction, WALLX 31, level
  select; TORN DECK, SWINGING WRECK, BULL, THROWER, endless WAVES, results crane;
  WARM-UP ZONE, four STAGES per run, RANK + scorecard, combo milestones, `recoverFall()`.
- R10-R12: fog, camera pull-back, pop-up cap; wall UV retile, cliff vertex-colour fix;
  SHADOWS FIXED, plank deck, PMREM env, motes + light shafts, brass HUD.
- R13: ADRENALINE, THE GUN CAR, THE ROTTEN DECK, 3 new runs (17-19), medal scorecard.
- R14: WANTED RIDERS (bounty board), outfit unlocks, time medals, pop-up fan-out,
  named combo tiers, bounty payout polish.
- R15: gorge mid-distance layer (buttresses / rim spires / rock bridges), opening runs
  lengthened to 45-80 s, wanted riders placed by fraction of distance, rider value bands,
  bounty loot drops, `DBG.auto` bot, real fps counter, menu reframed.
- R16: gamepad + touch input, wider run rail with stage ticks, single banner queue.

## ROUND 17 — ART DIRECTION / LIGHTING PASS

### The 10 worst problems, as seen in the screenshots
1. **THE CLIFFS WERE BRUSHED WOOD VENEER, AND THE CAUSE WAS NEVER THE TEXTURE.** u ran
   0..169 over 3350 m (a 20 m tile) while v ran 0..6.4 over ~53 m of height (an 8 m tile):
   a 2.5:1 anisotropic stretch. Thirteen rounds of texture surgery could not fix a texture
   being stretched.
2. **THE VERTICAL GRAIN WAS THE VERTEX COLOURS.** `stain` = `sin(wz*0.17)`, `fine` =
   `sin(wz*0.9)`: two pure sines in z painting perfectly regular stripes at 37 m and 7 m
   periods down the whole face. A regular vertical stripe pattern IS wood grain.
3. **EVERYTHING WAS FLAT-LIT.** Four directional lights + a hemisphere + an environment
   meant no surface in the frame was ever in real shade. The whole gorge was one pale
   peach wash with no picture in it.
4. **THE VANISHING POINT WAS A WHITE HOLE.** `pal.fog` is a pale peach, so every distant
   object dissolved into milk and the middle third of the frame went blank.
5. **ROUND 16 TURNED THE HERO INTO A BLACK BRICK.** A 0.58 x 0.66 box of near-black
   leather was glued to his back; from the chase camera that is ALL you see — a brown hat
   on a black slab, for the entire game.
6. **A DARK SLAB FLOATING IN THE SKY.** A buttress could sit at `py = 18 + h*0.14` with
   `h` up to 46, so it stood 20 m above the cliff line, and its instance value went as low
   as 0.44 — a black hole punched in the cliff, hovering.
7. **THE SPEED LINES SCRATCHED THE SKY.** They spawned on a full sphere around the lens,
   so a third landed above the canyon rim over open sky, and 65 % were near-white — dirt
   on the glass by day, lens damage by night.
8. **THE HUD WAS NINE CHIPS IN ONE FLEX-BAG.** Rows broke wherever the widths happened to
   land, chip heights disagreed, the adrenaline meter floated in the middle of line two,
   and the right-hand column was four unrelated widgets with no edge to them.
9. **THE MENU AND LEVEL SELECT WERE STICKERS ON A SCREENSHOT.** The swatches and RIDE sat
   straight on the sunlit deck; the level cards were `.88` alpha so the bright planks read
   through the word "locked".
10. **THE SCORECARD PRINTED "LOOT 16/8"** (fifteen rounds old) and an empty results star
    was olive-tan, which reads as a third star that failed to light.

### What changed
- **SQUARE ROCK TILES.** The wall UV is now world-metric — `wz*0.0769`, `y*0.0769`, a true
  13 m x 13 m tile — with anisotropy 8. The cliffs finally read as sandstone.
- **THE SINES ARE GONE.** `stain` / `fine` are fbm now: still running top to bottom, no
  longer periodic, so no comb lines. The wall texture got two octaves of bolder value
  masses (.06-.26 alpha instead of .035-.10) — a big read at 60 m, a fine read at 15 m.
- **THE LIGHT IS THE SUN'S AGAIN.** Fill 1.25->0.52, second fill 0.95->0.36, rim
  x0.52 on day runs. The shaded cliff is genuinely shaded now and the picture has depth.
  **Night runs keep 0.92 / 0.66 / x0.86** — cutting them as hard as the day runs turned
  every night level into a black frame (that regression was caught and fixed in-round).
  The grade pass also got a stronger S-curve, more saturation and a 1.10 contrast lift.
- **THE DISTANCE IS DUST, NOT MILK.** Fog is the palette fog pushed 30 % toward the
  horizon hue and down 26 % in value, near plane out to 38/30 m. The vanishing point now
  has a value and the far consist dissolves into coloured air.
- **THE RIDER OWNS HIS BACK AGAIN.** The black vest box is gone; the duster (cream
  `coat2`) is the biggest value on the figure, with the dark reduced to THIN anatomical
  accents — a shoulder yoke, a spine seam, a back gun belt, and dark hems on the two
  cream coat tails. Torso outline shell 1.16 -> 1.09. He reads as a running man, not a brick.
- **BUTTRESSES CAPPED AND LIFTED** (`py` clamped to 13, value floor 0.44 -> 0.66): no more
  floating dark slabs above the rim.
- **SPEED LINES LIVE IN THE AIR, NOT THE SKY**: a horizontal ring BELOW the lens, opacity
  0.50 -> 0.34, amber/gold instead of white.
- **THE HUD IS TWO INSTRUMENTS NOW.** Top-left is two deliberate rows on dark console
  plates (STATE: hearts / loot / K.O. / bounty; TOOLS: adrenaline / dyno / flawless /
  warm-up), every chip the same 30 px height. The right column is one brass plate.
- **THE MENU AND LEVEL SELECT ARE DESIGNED SCREENS.** RIDE / LEVELS sit on a fixed
  full-width console plate at the bottom (which also unclogs the rider's silhouette), and
  the level cards are opaque plates under a screen scrim.
- **LOOT 12 (QUOTA 8) — MET +4**, and empty results stars are outlined slots.

### Verified with shot.mjs (22 screenshots, zero console errors everywhere)
Menu, level select, run 1 played by the bot from 0 m to a loss, run 11 (night) played
live, `#win` and `#lose` panels, punch / slide / dynamite / adrenaline controls, 60 fps
throughout.

### Still weak (round 18 starts here)
- **THE NEAR-LEFT WALL IS STILL THE BIGGEST THING IN FRAME.** It is a lit rock face now,
  but it is 28 m of smooth mass on the left third and nothing in it is nearer than 3 m.
  It needs real near-field relief (ledges, scree, a culvert mouth) or the walls need to
  open up where the camera can see them.
- **THE DECK STILL READS AS A BOARDWALK.** No wheels, bogies or coupling visible between
  cars from the play camera. This has been on the list since round 12 and is untouched.
- **THE LOOT BAG IS A BEIGE SPHERE.** It is the one prop the player is steering toward
  for the whole run and it looks like a balloon.
- **THE BANDITS ARE STILL SMALL DARK BLOBS.** `M.band` 0x2a2c3e at 40 m on a dark deck is
  a silhouette with no read; they need the same value-separation pass the rider got.
- **THE ROCK BRIDGE IS A FLAT-SHADED SLAB** with no texture, so up close it is cardboard.
- **THE STAGE / "ALL THREE STARS" BANNER IS A LARGE DARK PLATE ACROSS THE MIDDLE** of the
  frame at exactly the moment you need to see the next obstacle.
- **THE BOT DIES ON RUN 1 AT ~530 m.** Still the only difficulty evidence available; the
  early curve has never been tuned against a competent player.
- **MEDALS ARE STILL ONLY SHOWN, NEVER SPENT.** Outfits are the only sink.
- **THE RESULTS PANEL STILL PRINTS "0s RUN"** on an instant win (minor, but it shows).
