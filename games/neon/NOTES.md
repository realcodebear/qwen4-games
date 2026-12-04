# Neon Drift — iteration notes

## Round 2 (art direction pass — "nothing may look placeholder")

Rounds 1–4 (see git history / old notes below) fixed the *game*: levels, sectors, stars,
unlocking, a readable car silhouette, the road shader, the FX pool. Round 2 was purely about
how it **looks**, and it started from ~35 screenshots (menu, first seconds, lane change, jump,
boost, gate, void, slalom, crash, win panel, lose panel, pause, `#all`).

### The 10 worst problems at the start of this round

1. **The overhead arches were the ugliest thing in the game.** Two 15 m boxes at ±14.2 with a
   beam on top, tilted by the full road bank: they rendered as skewed neon rectangles cutting
   across the sun and sky. Every single screenshot had one. Pure debug-wireframe read.
2. **The skyline was pixel confetti.** One 64×64 texture of randomly-coloured, randomly-sized
   rectangles with a 62 % skip, stretched by the box scale. No regular grid, no per-building
   palette, crowns floating 0.075 units above the roofs, no spires, no base contact.
3. **The car read as a face, then a boat, then a van.** Two bright round thruster cores side by
   side = eyes; a 2.1 m cyan wing bar over the roof = a handle; a 2.12 × 5.0 box = a slab.
4. **The whole frame was muddy.** No tone mapping, a heavy CSS vignette, and mid-tones collapsing
   to black. Contrast was carried entirely by the neon.
5. **The road was flat blue-grey paint.** Plain white dashes with no glow, no reflection, nothing
   to give depth toward the horizon.
6. **Lamp posts were floating white bars.** The 0.16-unit dark mast was invisible at every
   distance, so only the bloomy head showed.
7. **Boost looked like a broken lens.** A full-frame radial blur smeared the sun and the whole
   skyline, and 70 white "laser" streaks sat in a ring that crossed the sky and the sun.
8. **The mountains were invisible.** Filled with 0x090320 against a 0x160530 sky: only the crest
   line showed, so the ridges read as stray glowing wires near the road.
9. **The HUD was generic.** Grey rectangles, a plain sans numeral, flat 6 px strips for goal and
   boost. Nothing about it belonged to a synthwave world.
10. **Start / pause / game-over were flat translucent slabs** that hid the game and looked like
    form dialogs.

### What changed

**Grade pass (rewritten).** Exposure + a *shoulder-only* highlight rolloff (linear below 0.72,
compressed above) so neon cores stay coloured instead of clipping to white; split-tone (a whisper
of violet in the blacks, cyan in the highlights — the first attempt lifted the shadows so hard
the night sky turned lavender, it is now 0.014/0.004/0.030); saturation; an S-curve; in-shader
scanlines + a slow rolling band (the CSS `#scan` layer is gone); vignette moved from CSS into the
pass; radial aberration; and the zoom blur now only touches the corners (`smoothstep(0.46,1.08,r)`).

**Skyline (rewritten).** Four canvas facade variants, each a **regular 4×4 window grid with one
palette per building** (warm amber / cyan / magenta / mixed) plus dark service floors and slab
lines. A custom `ShaderMaterial` takes per-instance `aRep` / `aOff` / `aTint` / `aLit` attributes
so the tile is rescaled to a **constant real-world window pitch** (~3.2 m across, 4.4 m up) — a
100 m tower now has more floors than a 20 m one instead of stretching the same rectangles. The
shader also does a vertical wall gradient, a street-shadow falloff, a magenta base glow, manual
fog and manual instancing (`#ifdef USE_INSTANCING`). Roofs are flush, crowns pulse, tall towers
get a spire and a blinking aviation beacon.

**Gantries (rewritten).** The old arch is now a lit portal frame: 8.6 m posts at ±(ROAD_HALF+3.2),
a truss beam with diagonals, seven downlights, two inner light columns, a pulsing brightness that
falls off with distance, an additive halo plane under the beam, and only 30 % of the road bank.
It finally reads as highway furniture instead of a wire over the sun.

**Car (rebuilt for the rear three-quarter view, which is all the player ever sees).** Proportions
first: 1.88 × 5.35 instead of 2.12 × 5.0. Deleted: the round thruster cores, the vertical tail
fins, the cyan wing bar, the torus rims. Added: a low narrow wing on real endplates, one cyan
full-width tail bar, dark exhaust housings with a single magenta strip underneath, a finned
diffuser, an engine deck with cyan slats and magenta shoulder strips, haunch vents, a brighter
hull (emissive + envMapIntensity 2.8) and a stronger cyan edge outline. **The car is cyan with
magenta underneath** — the road edges and skyline are magenta, so a magenta car vanished into it.
A back/key light was added because the camera only ever sees the back of the car.

**Road.** Darker wet-violet tarmac, a horizon sheen term, a warm sun-glare column down the far
centre, a slow energy pulse running away from the player, lane dividers with a **glowing core plus
a soft halo**, hotter magenta edges with a cyan inner pinstripe. The void now telegraphs with
hatched edge stripes and scrolling chevrons in the middle third (kept narrow and dim — the first
attempt at 0.16 full-width washed turned the whole road orange, which is exactly the bug round 4
had fixed).

**Light rigs.** Masts are visible now (0.26 units, emissive violet, with their own neon edge
strip) and every head spills an additive cone onto the shoulder. Lamp heads are dimmer so they no
longer bloom into a white blob.

**Boost / speed streaks.** 96 short cyan rails confined to |x| 8–24, spawned close (−8…−34),
length ×2.7 at most, thinner and dimmer. Blur cut from 0.11 to 0.055 and corner-only. The sun and
skyline stay crisp at 250 km/h.

**Mountains.** A fourth, further ridge; every ridge is now a filled silhouette with a vertical
gradient and a crest-warmth term, so they read as mountains with depth instead of wires.

**Crash.** The white core flash and the giant white/cyan ground donut are gone (they read as a UI
reticle). Now a dimmer flash, a magenta fireball and two tight hot rings.

**UI (restyled).** Chamfered neon plates with clipped corners, an inset neon keyline, a top
hairline and a scanline overlay; cockpit corner brackets; segmented, animated boost and goal
meters; chamfered buttons. Start, pause, win and lose panels all share the treatment and are
opaque enough to read over the city. The menu camera pulls back 3.6 units so the hero car and the
city are both in frame.

### Verified
Zero console errors in every run. 60 fps over a 3 s count during play. The test autopilot still
**clears sector 1 twice (900 m, 10–12 orbs, 1220)** and reaches 3200 m on `#all`. Menu, play,
lane change, jump, boost, pause, void approach, crash, game over, win with 2 stars, "New Record",
sectors grid with progress and `#all` were all screenshotted and looked at.

### Still weak — start here next round

* **The car is better but not good.** The rear now reads (cyan bar, dark hull, tapered wedge) but
  from the menu's higher angle the top deck is still busy and the canopy is a shapeless dark
  oval. It wants a real cockpit silhouette and a nose that reads when you see it from the side.
* **The city is very dense.** 24 slots × 2 sides at 19 m spacing means the road is a canyon; on
  some stretches it competes with the playfield. A distance-based thinning or a second, lower
  "foreground" row would help.
* **Lamp cones are still barely readable** and the masts read as fat purple columns rather than
  light rigs.
* **Sound was not touched at all** — one engine drone, one wind layer, one 4-voice loop that never
  changes between sectors. Still the thinnest part of the game.
* **No quality guard**: bloom + the grade pass are a fixed cost, untested on a phone.
* **The void chevrons are loud.** They telegraph well now but they are the loudest thing on the
  road; a human playtest should decide whether that is right.
* **Difficulty is still tuned by reasoning, not feel.** Orb goals (8/16/24/32/40/50) are guesses.
* **Replay depth is shallow**: stars, best score and unlocks, but no ghost, no daily, no cosmetic
  unlocks — the car never changes.

---

## Earlier rounds (compressed)

* **R1–R3**: built the endless runner, the synthwave world, the car, the FX pool, the audio.
* **R4 ("iteration 4")**: the big rework. Added seven **sectors** with goals, 1–3 stars, best
  scores, unlocks and a sector-select screen; moved towers to a fixed lateral band so the curved
  road can never run through one; fixed the camera swinging the car off-centre; rebuilt death,
  the void and the trail; added the pooled particle system; two-screen flow with a win panel.
  Its own notes listed the ten problems it fixed (unreadable car, no levels, towers on the road,
  camera drift, unreadable death, "the road is on fire" void, an empty first 300 m, a broken
  ribbon trail, dead arch code, a translucent start screen).
