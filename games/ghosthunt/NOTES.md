# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
- **Hook (first 10 seconds):** you are in a dark foggy mansion with a flashlight; a glowing
  wisp floats in front of you, you aim the crosshair and CLICK — white flash, shutter sound,
  the wisp bursts into cyan sparks and "+100" floats up. Instant.
- **Core loop:** hunt wisps across 6 mansion floors, flash-snap them (one flash can catch
  several — combos up to x5), don't let the wisps touch you (3 hearts). 1-3 min per floor.
- **Why different:** the only first-person game in the registry; no other game has a
  flashlight, fog, or photo-snapping as the verb. Genre (stealth-horror-lite capture),
  controls (WASD + drag-look + click-snap), camera (first-person) and art (haunted mansion
  candlelight) all differ from every existing game.
- **Earlier mistakes avoided:**
  - *dark-on-dark / invisible threats:* wisps are self-lit (MeshBasicMaterial) with glowing
    orange eyes and an additive halo, always readable against dark walls; hazards have a red
    vignette + wail audio telegraph.
  - *camera in geometry:* first-person camera collides via the same AABB push-out as the body.
  - *unfair spawn pressure:* wisps spawn >=19 m away, 2.5 s spawn invulnerability, spawn-zone
    exclusion for pillars/stubs/crates.
  - *can't-find-the-last-one rage:* a "spirit compass" arrow appears when <=2 wisps remain.
  - *bloom blowout:* bloom threshold .85, strength .55; no emissive above ~1.0.
  - *pooling:* one 420-point particle pool + one dust field, zero per-frame allocation.

## What is built
- 6 floors (Foyer..Attic): bigger arena, more/faster wisps, purple **sprinter** wisps that
  dash in cycles (floor 3+), thicker fog each floor. Seeded layouts: pillars, wall stubs,
  crates, portraits, flickering chandeliers.
- Flash-snap with cooldown meter, LOS raycast (no captures through walls), combo window 5 s,
  time bonus, stars = hearts left (flawless = 3 stars), best score per floor in localStorage,
  level-select with stars/locks, `#all` unlocks everything, `#dbg` shows wisp-state debug.
- VFX: white flash + camera shake + 40 ms hit-stop on every snap, wisp burst (upward-drifting
  additive sparks), hurt burst + red screen pulse, dust motes in the light, danger vignette
  pulse, floating score text, win confetti-bursts, chandelier flicker, head-bob.
- Web Audio: shutter noise, capture chime arpeggio (rises with combo), hurt thud, ghost wails,
  win/lose stingers, low ambient drone.

## Still weak
- **Sprinter dash telegraph is weak** — a purple wisp closing at 4.5 m/s gives ~0.5 s warning;
  it needs a wind-up squash or an eye-flash before dashing.
- **Flashlight cone is subtle** — the SpotLight pool reads well on the floor but walls stay dim;
  a faint volumetric cone (additive cone mesh) would sell the fantasy more.
- **No pause key / no mouse sensitivity option**; drag-look is the only pointer control.
- **Ghost pathing is straight-line** — they clip through pillars (fair but dumb-looking);
  simple steering around the nearest box would be better.
- Floor 1 par is untested by a human at speed; the 140 s time-bonus line is a guess.
