# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 10 floors, 10 wisp species + the house throwing furniture, per-floor CURSES,
an endless Vigil, combos, bounties, star-gated RELOADS, an S/A/B/C rank per floor, 3 hearts,
1-3 stars per floor, best scores saved. `#all` opens all.

## Rounds 0-13 (summary)
- **R0-R2** WASD + drag-look + click-snap, seeded floors, particle pool, Web Audio, level select
  with stars/locks, `#all`; pointer lock, sprint, spirit sense, pause; art pass (spectre rebuilt,
  OutputPass fix, film grade, volumetric beam, viewfinder HUD, captured-polaroid strip).
- **R3-R5** species table + per-floor `mix`, the endless Vigil with waves; readability + juice +
  goals (bounties = stars, capture shockwave/suck/hit-stop/slate-mo); silhouette rewrite.
- **R6-R8** bug/controls round; art direction (one palette per floor, real wood/wall/stone/rug
  textures, brass UI); the readability round (MIRROR echoes, SWORN chained pair, floor 9 CHAPEL).
- **R9-R11** depth: per-floor CURSES with multipliers, EMBER, RELOADS, pars; polish (robe
  geometry, torch exposure, curse banner, camera recoil + muzzle light, footsteps, lock bracket).
- **R12** the lighting round: cool moon fill for the middle distance, per-floor floor hue/sheen,
  rug textures at their own aspect, candle clipping, ransacked clutter, broken UI.
- **R13** new content: LEECH (latches to the camera, jams the flash), THIEF (chase it or lose
  score), POLTERGEISTS (the house throws furniture; shoot it down for +120), floor 10 BALLROOM,
  a fifth bonus bounty, HUD rebuilt for five chips.

## Round 14 — the ten worst problems, and what I did about them (this round)
1. **The first mouse move after pointer lock whipped the lens ~11 degrees off target** (the
   synthetic re-centring jump was clamped to 90 px, which is still 0.2 rad). Verified with
   `__dbg()`: pitch 0.035 -> 0.233, yaw 0 -> -0.198 on a single click. The first two events after
   a lock are now swallowed and the per-event clamp is halved to 46 px.
2. **The floor-select Back button was below the fold** and the bottom row of floors was cut off
   (10 cards at 4-up). The grid is now 5-up (box-sizing fix), it scrolls INSIDE the panel, and the
   title + Back are pinned, so all ten floors and the way out are always on screen.
3. **Nothing escalated inside a floor** — three minutes at one tempo. NEW: **THE HOUSE WAKES**.
   At half the wisps caught (or 55 s, or 26 s + 2/wave in the Vigil) a full-screen banner fires:
   every remaining wisp aggros from anywhere, moves 45% faster, its eyes burn red, and everything
   you catch is worth x1.35 for the rest of the floor. The objective chip rewrites itself to say
   so. A real risk/reward beat and a reason to finish fast instead of pottering.
4. **The poltergeist was unseeable and unfair** — telegraphed with a floor ring you were not
   looking at. Every live poltergeist now gets a red screen-edge chevron with an `INCOMING 23m`
   label (clamped inside the frame), a pulsing `INCOMING — THE HOUSE THREW SOMETHING` band, and
   the FIRST throw of every floor gets a 1.9 s wind-up instead of 0.85 s so the language is
   taught before it is used against you.
5. **The thief was under-telegraphed** — a black coat at 20 m and a blink you never saw coming.
   It now carries a big gold beacon over the hood and a gold pool of light on the floorboards that
   flares and speeds up as it panics; a HUD chip reads `A THIEF IS LOOSE IN THE HOUSE — 10 M`
   (or `THAT THIEF HAS 240 OF YOUR SCORE`) and turns into a pulsing
   `IT IS ABOUT TO VANISH — CORNER IT NOW` inside 7 m.
6. **The latched leech read as a wisp in the room**, not as something on you. Three writhing green
   tendrils are now drawn every frame on a 2D overlay from the bottom of the frame up to its body,
   with a gripping glow at the mouth. The green edge-burn was also a full-frame tint that erased
   the room — it is now an edge gradient.
7. **The reloads were three invisible stat sticks** behind 9/18/27 stars, so almost every minute
   was played bare-handed. Gates are 5/13/22 and each reload now has an identity: a different torch
   colour in the volumetric shaft (`uCol` uniform) and the spot light, a different cone width
   (STEADY HAND) or beam length (DEEP FLASH), and a matching HUD accent.
8. **No grade and nothing to beat.** Every floor has a TARGET score on its card and an S/A/B/C
   rank (S >= 1.3x target) from your best, shown on the card and as a big letter on the win panel
   with `was <old best>` and `S rank needs <n>`.
9. **The top of every room was a black void** — nothing in the rig lights a down-facing surface.
   The ceiling plaster now carries a cool moon-tinted lift with an emissive map, so the mouldings
   and panels read at the top of the frame instead of a flat black band (and it is not a light
   panel — the R12 mistake).
10. **The poltergeist trail was a blizzard** (3 particles/frame at 0.38 m = ~60 star sprites per
    object repainting the room) and the **bounty chip row collided with the floor plate and hearts**
    on the 11-wisp floors. The trail is one small spark at ~40/s; the chip row is a centred,
    wrapping row inside side margins.

Also this round: the wisp beam shader alpha 0.55 -> 0.85 (the flashlight was the game's title and
barely visible), and test hooks `window.__abil(i)` / `window.__stars(n)`.

## Verified this round
Zero console errors on: load, menu, floors (10 cards + Back), floor 1 play + capture + combo,
THE HOUSE WAKES banner, win panel with S rank, poltergeists on floors 3/7/8 (markers, trail,
shot-down), leech latch + tether + shake-off, thief beacon + chip, vigil wave 1-2, lose panel,
reload equipped (DEEP FLASH beam). 18 screenshots reviewed.

## Still weak (start the next round here)
- **THE WISPS STILL READ AS SOLID BLUE STATUES UP CLOSE.** At 3-8 m the robe is an opaque cone with
  a bulb head; the tattered hem never reads and there is no transparency gradient down the body.
  The silhouette pass has been deferred three rounds — it is the biggest remaining art problem.
- **THE WAKE BEAT IS NOT TUNED.** x1.35 and 1.45x speed on floor 10 with 14 wisps may be a wipe;
  it has never been playtested end to end by a human. The banner also fights the CURSE banner if
  you catch two wisps in the first 3 s (both use #waveb).
- **The reload look change is subtle in practice.** The beam is still faint in a bright room; a
  player may never notice they are running DEEP FLASH. It needs a HUD tell (a bar or a lens ring).
- **The music was still not touched** — it runs, nobody has made it good, and the wake event does
  not change it beyond `danger`.
- **No audio for the new tells**: the thief panic, the wake and the tether are all silent-ish.
- The win/lose panels are still the R9 layout; the win panel is now busy (rank + stars + stats).
- The vigil has no rank/best-per-wave framing, and its "one more try" loop is thinner than the
  floor loop (no unlock from vigil score).
