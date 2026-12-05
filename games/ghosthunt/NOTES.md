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

## Round 15 — the ten worst problems, and what I did about them (this round)
1. **THE WISPS WERE SHINY BLUE PLASTIC.** Four rounds deferred. The robe was shaded as an opaque
   sheet with a fake key light, so at 3-8 m every wisp was a glossy balloon. GHOST_FS mode 0 is
   rewritten: alpha is now fresnel-driven (dense at the silhouette, vapour where it faces you),
   multiplied by drifting vertical striations and a waist-down dissolve, so the figure is smoke
   with a rim instead of a surface. Verified at 3/6/8/13 m.
2. **A BRIGHT WHITE HOULA HOOP FLOAT UNDER EVERY WISP.** The hem trim ring was animated to .5
   opacity at the hem while the robe now dissolves above the floor. The mesh is gone; a soft
   additive foot-fog sprite (no hard edge at any distance) carries the bottom.
3. **THE HEAD WAS A SMOOTH ALIEN BULB.** The cowl was as wide as the shoulders. It is now .76 x
   1.16, sits on the shoulder line, the throat and face cavity shrank with it and the eyes are
   smaller and closer together, so the mantle is the widest thing on the figure — a person in a
   robe, not a head on a tail.
4. **A WISP IN YOUR FACE WAS A FULL-SCREEN BALLOON.** The near fade bottomed out at 5.2 m. It now
   runs 4-7 m, so a wisp that closes on you dissolves past your shoulder instead of blocking the
   lens; the thing you flash away reads as a scare, not a statue.
5. **WIN / LOSE / PAUSE WERE BARE TEXT ON A BLACK VOID.** All three are now brass-framed CARDS:
   a rank medallion, the grade, target/S-need, bounty chips, a real stat grid (time/par, bonuses,
   combo, wisps, hearts) and one big SCORE line. The lose panel got the same treatment and its
   title no longer wraps.
6. **PAUSE TOLD YOU NOTHING.** It is a card now: floor + objective + curse, which bounties are
   still open, wisps caught, time, score, hearts, and a controls reminder. (NEW `fillPause()`.)
7. **THE CURSE BANNER PRINTED STRAIGHT THROUGH "PAUSED".** A pending banner timer re-showed the
   banner after the panel had cleared it. Both banner timers now bail if `state !== 'play'`.
8. **SCORE TEXT COLLIDED WITH ITSELF AND LEFT THE SCREEN.** The capture text passed `comboSlot()`
   in AND floatText called it again, so a five-chain stacked twice as far apart and printed the
   last one over the objective plate. floatText now owns the slot, clamps every line between the
   chips and the hint bar, and drops to the next free line when two messages land in one frame.
   The COMBO readout moved off the bounty row and now sits beside the reticle.
9. **THE CAPTURED FILMSTRIP WAS SIX IDENTICAL BLUE BLOBS** — the trophy shelf said nothing. Each
   print is drawn from the species table: its own colour, a species mark (crown, shards, coins,
   teeth, fuse, chain, mirrors) and its NAME written on the white border.
10. **THE NORTH-WALL WINDOWS WERE NEON SQUARES, AND THE EDGE MARKERS RAN OFF SCREEN.** The pane
    texture was near-white blue and the bloom pass turned it into glowing tiles; it is moonlit
    glass now. `INCOMING 23m` was in a fixed 64 px box and printed half off the right edge — the
    labels size to their text, centre on the marker and clamp inside the frame.

Also this round: test hooks `window.__tp/__look/__g/__fps`.

## Verified this round
Zero console errors on: load, menu, floors, floor 1 play + capture + combo, floor 3 chain, win
card (S rank, stars, bounty chips), lose card, pause card, vigil wave 1, leech, thief, poltergeists
on floor 7, 60 fps reported throughout. ~26 screenshots reviewed.

## Still weak (start the next round here)
- **THE WISP SILHOUETTE IS BETTER BUT NOT DONE.** The hood is still a smooth dome and the arms
  read as stubs at 4-6 m; a proper cloak + hands pass is still owed. The figure only really reads
  beyond 8 m.
- **THE CLOSE-RANGE FIX IS A FADE, NOT A DESIGN.** Wisps under 4 m are invisible by choice. A
  "it is inside your guard" beat (a silhouette rushing the lens, a breath sound) would be better.
- **THE WAKE BEAT IS STILL UNTUNED** (x1.35 / 1.45x on floor 10) and has never been playtested
  end to end. The CURSE and WAKE banners still share #waveb.
- **The music was never touched** and there is still no audio for the wake, the thief panic or
  the leech tether.
- **The reload tell is still subtle** — no HUD indicator for which reload is equipped.
- **The vigil loop is thinner than the floor loop**: no rank, no per-wave best, nothing unlocked.
- **Floating text is now legible but crowded** — six messages in a burst still stack down the
  middle of the room. A per-event anchor (at the wisp) would be the real fix.
- The bottom third of every room is empty floorboards; nothing lands the camera low in the frame.
