# Neon Drift - iteration notes

## Round 5 - full playthrough polish (start screen -> win/lose -> restart)

Focus was making the whole loop look and read like a finished game. Old rounds
summarised at the bottom.

### The 10 worst problems found (from 20+ screenshots)

1. **The car's geometry was inside-out.** `loft()` emitted inverted triangle
   winding, so every vertex normal pointed INTO the hull. With
   `side: DoubleSide` the symptom was hidden but the shading was backwards -
   which is why four rounds of light re-balancing never fixed "the car is a
   muddy pink lump". This was the root cause of the #1 complaint.
2. **The camera was too low and too close.** At CAM_Z 7.1 / eye 2.66 the car
   filled the bottom third and was cropped, and you could not read a hazard
   until it was ~0.6 s away.
3. **The barrier gate was a wooden construction sawhorse.** Brown base
   material (0x2a1204), warm hazard stripes, two yellow balls on posts. The
   least neon object in a neon game, and the thing that killed every test run.
4. **The light trails rendered as two big glowing wedges** under the car -
   flat ribbons whose near end sat 6 m from the lens, projected ~120 px wide.
5. **The skyline out-shouted the road.** Window lights at full brightness on
   both sides from horizon to top of frame; hazards did not pop.
6. **The lamp "light cone"** was a 4.2 x 5.6 additive sprite beside the road -
   a dull grey smudge on the lens in almost every shot.
7. **Sector 1 killed you in four seconds.** First barrier at 132 m, no orb run
   before it, 21% chance of a two-lane gate. A tutorial that ends before it
   teaches.
8. **Orbs blew out to white blobs.** Emissive 2.3 + a 1.7 m halo + bloom meant
   a line of six read as one smear and you could not tell which lane it was in.
9. **The lane indicator was a flat blue carpet** down the middle of the road -
   a hard-edged rectangle that read as a rendering artifact.
10. **The crash was a white flash, not an explosion.** Flash ball + fireball +
    a 90-intensity point light whited out the frame; the shards faded in 0.7 s
    and the car was simply gone 1.25 s later.

### What changed

**Car + materials (fixes 1, 2, 4)**
* `loft()` now measures the signed volume of its own index buffer and flips
  the winding if it is negative, then recomputes normals. Hull and canopy both
  shade correctly now. This is the single biggest visual change of the round.
* Hull rebuilt: lower, longer, 9 sections tapering to a narrow tail, and the
  cross-section ring re-shaped so the **shoulder line sits low** and the deck
  pulls in above it. The deck lip, endplates, flank glow strips, exhaust
  housings and diffuser fins are deleted - each one either stuck out past the
  silhouette or glowed. The tail is now one graphic: dark recessed panel,
  single full-width cyan bar, two magenta corner blades.
* Hull material cooled (metalness 0.9 -> 0.62, envMapIntensity 2.1 -> 1.05,
  base 0x1b1c48); canopy de-mirrored. Hemisphere light 0.85 violet -> 0.55
  blue, magenta kick 0.24 -> 0.13. The car is violet metal with cyan trim
  instead of pink.
* Added a **back-face cyan shell** 3% larger than the hull. It only works
  because of the winding fix; it draws a hard rim that makes a small car read.
* Camera: CAM_Z 7.1 -> 9.3, eye 2.66 -> 3.05, look-at 26 m further out and
  0.75 lower. The car is ~1/5 of the frame and the road reads a second earlier.
* Trails: width 0.30 -> 0.17, near cut pulled in to CAM_Z-5.9, emitted 0.26
  lower so they lie on the tarmac behind the tail.

**Hazards and readability (3, 5, 6, 8, 9)**
* Gate rebuilt as a **neon energy fence**: near-black pylons with octahedron
  caps, a glowing top rail, a scrolling striped **energy field** shader across
  the lanes, and the JUMP hologram printed on the object itself.
* Skyline: window brightness x0.55, crest 0.55 -> 0.30, fog pulled in
  (near 170 -> 110, far 760 -> 520). Road and hazards are now the loudest
  things on screen.
* Lamp cone 4.2x5.6 @ 0.24 -> 2.4x3.0 @ 0.16; pole material darkened.
* Orbs: emissive 2.3 -> 1.25, halo 1.7 -> 1.15 @ 0.30, ground pool brighter.
* The lane carpet is replaced by a **lane tracker**: two bright edge lines plus
  chevrons running forward, faded with distance.

**Pacing, feedback, death (7, 10)**
* Sector 1 first spawn 132 -> 235 m, single-lane gates only, and half of the
  first 700 m is orb patterns. Full sector-1 clear verified in one run.
* Crash: flash/fireball cut to ~40% of their old size and opacity, boom light
  90 -> 42, shards 40% bigger and alive for 1.7 s instead of 0.7 s, death
  panel delayed 1.25 -> 1.75 s so the slow-motion actually lands.
* HUD contrast: chips brighter (border 0.38 -> 0.62 alpha, larger type),
  `.lbl` at full opacity. The score/orb readouts were near-invisible before.
* Every sector cell in the menu now carries a one-line tag.

### Verified
Zero console errors in every run. Menu with tags, launch, lane change, jump +
landing, boost at 239 km/h with speed lines, mid-sector, sector-1 win panel
(Sector Cleared / 1 star / New Record / Next Sector), crash + Wiped Out panel,
retry. Full sector-1 clear reached in a single unattended run.

### Still weak - start here next round

* **The car still reads as a smooth loaf from directly behind.** The winding
  fix and the rim shell helped enormously, but the tail is a wide rounded wall
  and the canopy is nearly invisible at speed. It wants a visible rear deck
  break and a brighter cockpit.
* **Nothing was playtested beyond sector 1 this round.** Traffic, drones and
  phase walls only got a visual check; the gate rebuild changed their neighbour
  hues and nobody has confirmed sectors 7-8 still read.
* **The gate field is still stripey.** It reads as neon now, but the diagonal
  HAZ texture makes it slightly wooden up close. A vertical scanline field
  would be cleaner.
* **The menu backdrop got darker** when the skyline was dimmed; the attract car
  is half-hidden behind the panel.
* **Orb economy is thin**: a straight run through sector 1 collects 3 of 8.
  Star 2 may be too far for a casual player.
* **No quality guard** for weak GPUs (bloom + grade are still a fixed cost).
* **Sound is unchanged** and is still the thinnest part of the game.

---

## Older rounds (compressed)

**Round 3 - new content.** Added rival traffic (overtake for bonus), hunter
drones (lock your lane, paint it red, fire - leave it), phase walls (3 lanes
toggle deadly magenta / free cyan shortcut), shield and overdrive pickups,
sectors 07 Crossfire and 08 Blackout, and a Time Attack mode (42 s clock, orbs
add time, graded on distance). Rebuilt the car around the rear three-quarter
view, deleted the wing that read as a letter M, flattened the trails.

**Round 2.** Per-sector music moods, chain/near-miss scoring, level select with
stars and unlocks, four unlockable liveries, `#all` unlock hash. Noted that
sound was thin and that invisible death (neon voids) had to be fixed with a
bright repeated visual language.

**Round 1.** Core: 5-lane endless highway, lane/jump/boost, gates + sliding
pods + road voids, energy orbs, bloom + grade post FX, Web Audio synth bass,
slow-motion shard crash, localStorage bests.
