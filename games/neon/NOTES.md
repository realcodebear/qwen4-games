# Neon Drift — iteration notes

## Round 3 — NEW CONTENT (threats, pickups, sectors, a new mode) + car/lighting pass

Focus this round was real content; everything old still works (sectors 1-6, endless,
stars, unlocks, `#all`).

### The 10 worst problems at the start of this round (from 8 screenshots)

1. **The game had three threats total.** Gate, pod, void. Six sectors were the same
   three objects at different densities, so sector 6 felt identical to sector 2.
2. **Sector 1 was empty for hundreds of metres** — six consecutive in-game screenshots
   showed exactly one barrier on the whole road.
3. **The car was the ugliest object in the game.** A raised rear wing with endplates
   read as a letter **M** sitting on the roof; the canopy was a dark lump; ~14 tiny
   4 cm neon strips on the deck turned the top into confetti.
4. **The whole car was pink.** A magenta key light (1.7) + a magenta kick (0.95) + a
   magenta point light (6) on a violet hull erased the "cyan car" design completely.
5. **The trails were whiskers.** A vertical ribbon seen edge-on stuck out of the flanks
   as two thin pink lines whenever the car changed lane.
6. **Lamp posts were a fence of fat lilac columns** every 15 m at ROAD_HALF+2.1, so
   they crowded the playfield and read brighter than the road edges.
7. **No pickups besides orbs**, so there was nothing to steer *toward* — every decision
   was "avoid".
8. **No mistake was ever recoverable.** One clip and the run was over; no shield, no
   comeback, no "one more try because I nearly had it".
9. **Endless was the only non-level mode** and it had no goal, no fail state of its own
   and no stars — the least replayable part of the game was the last thing you unlocked.
10. **The menu had no reason to pick a sector**: every cell said the same three words.

### What changed — new content

**Three new threats, each a different decision.**
* **Rival traffic** (`pTraffic`) — an amber hover car with a lofted body, cyan-free
  silhouette, twin tail bars, a pulsing roof beacon, an amber chevron decal painted on
  the tarmac behind it and a ground glow. It keeps its own absolute speed (20-29 m/s)
  so the player *closes on it*: it drifts back down the road and is culled at z>16.
  Overtaking it cleanly scores +70 and a bit of boost. Spawns in 1-2 lanes, never
  blocking more than three.
* **Hunter drone** (`pDrones`) — a red octahedron in two counter-rotating rings that
  creeps toward your lane, then **locks the lane you are in**, paints it with a red
  targeting column + a shrinking ground reticle for 1.05 s (core flares, rings spin up,
  a lock blip plays), and fires. Be out of that lane. Dodging scores `DODGED`.
* **Phase wall** (`pPulse`) — a 3-lane wall that toggles every 2.9 s between **solid
  magenta (deadly)** and **phased cyan (a shortcut: +150, +22 % boost, +1 combo)**.
  Two lanes are always free, so it is risk/reward, never an unfair death. It has a
  solid tinted core plane behind the scanlines because the first version was nearly
  invisible at distance and read as an unfair kill.

**Two new pickups** (`pPickups`, every 5th pattern, dropped in a free lane).
* **Shield** — gold hex plate. Absorbs exactly one crash: gold shatter, ring, screen
  flash, hit-stop, `SHIELD LOST`, 1.15 s of invulnerability with a flicker, and a gold
  wireframe cage that orbits the car the whole time you hold it. New `shieldbreak`
  sound (three detuned blips + a highpass noise crack).
* **Overdrive cell** — magenta core in two crossed rings. 4.2 s of **free auto-boost,
  double score on every source, hull goes hot magenta, underglow flares**, HUD chip with
  a live countdown, and a `OVERDRIVE / DOUBLE SCORE` banner.

**Two new sectors + a new mode.**
* **Sector 07 Crossfire** (6600 m, 56 orbs) — introduces traffic + drones.
* **Sector 08 Blackout** (8000 m, 64 orbs) — introduces phase walls on top of everything.
* **Mode: Time Attack** — a completely different loop. A 42 s clock, **no finish line**;
  orbs add 1.15-2.05 s (scaled by combo), near misses add 0.5 s. The top bar becomes the
  clock and goes red and pulses under 8 s. Stars are graded on distance (1600/3200/5200 m)
  instead of orbs. Ending is a win panel ("CLOCK RUN ENDED"), crashing is still a loss.
* Every sector cell now shows a one-line **tag** ("DRONES PAINT YOUR LANE",
  "PHASE WALLS", "ORBS = TIME") so the grid tells you what is new in each one.

### What changed — the fixes

* **Car rebuilt around the rear three-quarter view.** Wing, supports and endplates
  deleted (that M is gone); replaced by a low deck lip. Deck slats, shoulder creases,
  vent glows and the magenta spine all deleted — the deck is now one dark slab with a
  single cyan intake slit. Canopy made taller/narrower with a **cyan ridge light** down
  its spine so the cockpit reads. Flank lines cyan, not magenta. Underglow and tail-bar
  glow shrunk so they stop smearing.
* **Lighting re-balanced** so the hull reads as violet metal with cyan trim: key light
  magenta→violet at 1.15, kick 0.95→0.42, car point light magenta→violet at 4.2, hull
  darker and more reflective (metalness .88, envMapIntensity 3.4).
* **Trails lie flat now** (ribbon spread along X instead of Y) and are wider, so they
  read as light blades under the car instead of whiskers off its flanks.
* **Lamp posts**: mast 0.26→0.17 wide, emissive cut in half, pushed out to
  ROAD_HALF+3.4. They stopped being the loudest thing beside the road.

### Verified
Zero console errors in every run. Menu (9 cells, tags, modes), play, lane change, jump,
boost, sector 7 with drone + traffic on screen, overdrive banner + double score, phase
wall kill panel, time-attack launch, game-over panel, `#all` grid — all screenshotted.

### Still weak — start here next round

* **The car is better but still not good.** It no longer has the M or the confetti, but
  from the chase camera it is still a rounded pink-lit lump: the nose never reads, the
  flanks are flat, and the hull is still warmer than the cyan trim. It wants a proper
  faceted wedge with a visible shoulder line and a cooler base colour.
* **The new hazards are only proven to spawn, not to be fun.** Nobody has playtested
  whether the drone lock (1.05 s) or the phase cycle (2.9 s) feels fair at 230 km/h.
  Both are guesses. The drone's homing rate and the wall's duty cycle are the two knobs.
* **Pickups are rare** (every 5th pattern) and there is no way to know a shield is
  coming — no warning, no "carry" state in the HUD until you pick one up.
* **Traffic cars never change lane**, so a 2-car block is a static wall. A blinker +
  lane change would make them feel alive.
* **Time Attack has no leaderboard, no best-time-per-sector link, and no visible
  "+time" feedback** except a pop at combo 3 and 6.
* **Sound is still the thinnest part**: one drone, one wind layer, one 4-voice loop that
  never changes per sector. Round 2 noted this; round 3 only added four SFX.
* **The void chevrons are still the loudest thing on the road.**
* **No quality guard** for phones (bloom + grade are a fixed cost).
* **Menu is very tall** now that cells are 4-5 lines; on a short window it will crowd.
