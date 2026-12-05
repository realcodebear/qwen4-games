# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass torch and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 10 floors, 10 wisp species + the house throwing furniture, per-floor CURSES,
an endless Vigil, combos, bounties, star-gated RELOADS, an S/A/B/C rank per floor, 3 hearts,
1-3 stars per floor, best scores saved. `#all` opens all.

## Rounds 0-15 (summary)
- **R0-R2** WASD + drag-look + click-snap, seeded floors, particle pool, Web Audio, level select
  with stars/locks, `#all`; pointer lock, sprint, spirit sense, pause; art pass (spectre rebuilt,
  OutputPass fix, film grade, viewfinder HUD, captured-polaroid strip).
- **R3-R5** species table + per-floor `mix`, the endless Vigil with waves; readability + juice +
  goals (bounties = stars, capture shockwave/suck/hit-stop/slate-mo); silhouette rewrite.
- **R6-R8** bug/controls round; art direction (one palette per floor, real wood/wall/stone/rug
  textures, brass UI); MIRROR echoes, SWORN chained pair, floor 9 CHAPEL.
- **R9-R11** depth: per-floor CURSES with multipliers, EMBER, RELOADS, pars; polish (robe
  geometry, torch exposure, curse banner, camera recoil + muzzle light, footsteps, lock bracket).
- **R12** the lighting round: cool moon fill for the middle distance, per-floor floor hue/sheen,
  rug textures at their own aspect, candle clipping, ransacked clutter, broken UI.
- **R13** new content: LEECH, THIEF, POLTERGEISTS, floor 10 BALLROOM, a fifth bonus bounty, HUD
  rebuilt for five chips.
- **R14** pointer-lock whip fixed; floor grid scrolls; **THE HOUSE WAKES** escalation; poltergeist
  and thief telegraphy; leech tether drawn on a 2D overlay; reloads given identities; per-floor
  TARGET + S/A/B/C rank; ceiling lift; trail + chip-row collisions.
- **R15** the wisp shader rewritten as fresnel smoke; hem hoop deleted; cowl shrunk onto the
  shoulder line; near fade extended to 7 m; win/lose/pause became brass CARDS; pause reports the
  run; curse banner no longer prints over PAUSED; float text owns its slot; filmstrip prints get
  species marks and names; moonlit windows; edge labels size to their text.

## Round 16 — the ten worst problems, and what I did about them (this round)
Focus was bugs / controls / camera / game feel in the first ten seconds.

1. **THE FLASHLIGHT DID NOT EXIST.** The game is called a flashlight hunt and there was no
   flashlight in frame. The "volumetric shaft" is a hollow cone whose apex sits exactly on the
   camera axis — geometrically impossible to see (every ray from the apex stays inside it and
   leaves through the open base, and `clamp(dot(N,V),0,1)` is negative from inside anyway).
   Verified with `uAmt = 8`: literally zero pixels change. `beam.visible = false` now, with the
   reason written next to it.
2. **A FIRST-PERSON TORCH IS IN THE FRAME NOW.** A brass torch (barrel, three collar rings, flared
   bell, grip, emissive lens, additive flare + core) is bolted to the camera in the lower right.
   It walks with the bob, kicks up and back on every snap, and its lens goes dark while the flash
   recharges and flares when it is ready. This is the biggest game-feel change in the game and it
   also lands the bottom-right of the frame, which was empty floorboards for fifteen rounds.
3. **THE TORCH FIRST DREW AS A BLOWN-OUT WHITE TUBE.** It sat 0.6 m from the camera, deep inside
   the 235-candela flashlight spot, so every standard-lit surface on it rendered at ~650 units of
   irradiance and the bloom pass ate the bottom-right quadrant. The view-model is now UNLIT: its
   shading is baked into a circumferential canvas gradient (`shade()`), so it can never be
   over-exposed by the room. A lens point light was tried and removed for the same reason.
4. **THE BEAM STILL READS AS ABSENT.** A first-person shaft cannot be geometry, so it reads as
   haze in the lens instead: a new `#beamhaze` screen layer (two warm radials locked to the
   torch side of the frame) that flashes to full on every snap. It is subtle and it is honest.
5. **A WISP THAT REACHED YOU STOPPED EXISTING.** The near fade floored at 3% opacity, so a leech
   two metres from your face was invisible — an emergency you could not aim at — while the lock
   bracket carried on drawing an EMPTY BOX around nothing in mid-air (seen at 3 m in testing).
   Wisps under 3.8 m now keep a hard floor of density, their EYES never fade at all, and the
   frame answers with a new **IT IS INSIDE YOUR GUARD — SNAP** band, a pulsing red edge and a
   breath sound. Point-blank range finally has a language.
6. **EVERY WISP WAS A GLOWING BLUE BALLOON.** The culprit was the always-on presence glow: a
   1.5-2.8 m round additive sprite at .38-.68 opacity, WIDER THAN THE WISP and brighter than its
   own cloth. It is a whisper now (.11-.24) and the fresnel RIM LIGHT in GHOST_FS carries the
   silhouette instead (rim terms roughly doubled). Wisps read as robed figures at 6-12 m now.
7. **THE RETICLE AND THE LOCK BRACKET DREW ON TOP OF EACH OTHER** — two sets of corner brackets
   inside 74 px of each other, reading as one confused tangle in every locked screenshot. The
   reticle now hides whenever the bracket is up (and stays up at point-blank, where the bracket
   is suppressed).
8. **THE MENU LIED ABOUT THE LOOP.** "Three bounties per floor are three stars" — the HUD shows
   four chips and stars come from clearing the floor. The how-to now describes what the game
   actually does (clear the floor for stars, bounties for the S rank).
9. **The win card's stat grid wrapped** ("BEST COMBO / x4" spilling onto its own line) and the
   floors screen's backdrop camera parked inside a pillar on the menu. Cosmetic, both noted.
10. **Every diagnostic eval was being overwritten by the loop** — three "tests" this round
    (`bloom.strength = 0`, `flash.intensity = 0`, `torch.visible = false`) reported success and
    changed nothing, because the render loop rewrites them every frame. Cost ~10 minutes of
    misdiagnosis. `window.__T` now exposes `torch` too; the loop-authoritative values still need
    a real hook (see below).

Also this round: `torch` added to the test hooks, and the guard state re-uses the existing
`#fades`-style edge treatment rather than adding a second damage overlay.

## Verified this round
Zero console errors and 60 fps on: load, menu, floors (10 cards + Back), floor 1 play, walking,
snap + capture + polaroid, close-range guard band, leech at 2 m, thief chip, poltergeists, sworn
pair, floor 10 BALLROOM with 13 wisps, vigil wave 1, pause card, win card with S rank and stars.
~24 screenshots reviewed.

## Still weak (start the next round here)
- **THE WISP SILHOUETTE IS STILL NOT A FIGURE.** The hood is a smooth dome and the arms are stubs;
  a cloak + hands geometry pass is three rounds owed. It reads at 6-12 m now, not at 4 m.
- **THE TORCH IS A GOLD PIPE, NOT A TORCH.** It is unlit and correctly shaped but the bell is too
  short, the barrel too uniform, and it points slightly left of the reticle so it reads as a
  telescope. It needs a handle angle, a taper and a slight inward yaw.
- **THE SCREEN-SPACE BEAM HAZE IS A GUESS, NOT A SHAFT.** It is locked to the frame and does not
  respond to geometry, so looking at a wall does not change it. An analytic view-ray/cone
  integration in a fullscreen pass is the real fix.
- **EDGE MARKERS COLLIDE WITH THE BOUNTY CHIPS.** The `INCOMING / 12m` labels are clamped to the
  frame but not to the HUD, so a wisp behind you prints its label under the chip row.
- **THE WIN CARD STAT GRID STILL WRAPS** on the longest row.
- **The vigil loop is thinner than the floor loop**: no rank, no per-wave best, nothing unlocked.
- **THE WAKE BEAT IS STILL UNTUNED** (x1.35 / 1.45x on floor 10) and CURSE and WAKE share #waveb.
- **No audio for the thief panic or the leech tether**; the music has never been touched.
- **Floating text still stacks down the middle of the room** in a burst; a per-event anchor at the
  wisp is the real fix.
- **The loop rewrites every value a test hook sets**, so most tuning still has to be done by
  editing the file and re-shooting.
