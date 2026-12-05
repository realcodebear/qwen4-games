# Neon Drift - iteration notes

## Round 19 - focus: fun and depth (a risk economy, live goals, and killing the boost VFX)

### Older rounds, condensed
* **R5-R9** - hero car rebuild, engine trails, sector palettes, combo, shield /
  overdrive / magnet pickups, near-miss chains, the lane threat strip, touch.
* **R10-R12** - car proportions, art direction (killed the pink horizon, raised
  the lens, two-tone deck, tail light bar, wet asphalt).
* **R13-R14** - the sweeper, tractor beam, interceptor, nitro pads, checkpoints,
  reactive music, tamer bloom.
* **R15-R16** - hazard chevron bug, wreck camera, car readability, filled first 10 s.
* **R17** - the sun, the ridge + two city bands, hover pods, HUD plates.
* **R18** - seeker mines, plasma sentries + lances, three new sectors, the
  featured-threat system, speedometer fix, threat-strip range bars.

### The 10 worst problems at the start of R19

1. **THE BOOST VFX LOOKED LIKE A RENDERING FAULT.** 96 additive 10 cm bars,
   6-15 m long, 5-12 m off axis, 20 m from the lens: 400 px of flat cyan
   smeared ACROSS the skyline and the towers every time Shift was held, and
   one-sided (the road hid them on one side, the off-road grid on the other).
2. **NOTHING IN THE GAME REWARDED RISK.** Boost, near misses and orbs all paid
   flat rate; the optimal line was to coast in lane 3 and tap boost for the
   meter. There was no reason to drive aggressively.
3. **THE BADGES WERE A SURPRISE.** Three per-sector challenges existed but only
   appeared on the game-over panel, so during the run the player had no idea
   what they were working towards.
4. **THE CAR IS STILL A DARK LOAF** (open since R15). The chase lens only ever
   sees the tail face and rear deck, and those were lit by a 0.30 back light
   while every other light came from ahead.
5. **THE ORBS ATE THE HAZARDS.** Five lanes of cyan bloom at the horizon; a red
   mine or an orange gate next to a ribbon simply vanished (open since R18).
6. **POPS STILL LANDED ON THE SUN.** R18 moved them from 45 % to 31 % - which is
   exactly the horizon band. "COMBO x7" was printed over the sun every time,
   and stacked under the banner.
7. **THE TOP-LEFT CHIP ROW COULD NOT WRAP.** Five chips in a non-wrapping flex
   row overflowed the score plate as soon as shield + overdrive + tractor were
   all live.
8. **NO STAKE FOR LOSING.** Dying cost you your run and nothing else; heat,
   streaks and momentum all reset silently.
9. **THE RESULT PANEL SAID NOTHING ABOUT THE NEW SYSTEMS** (no read-out of how
   hot the run got).
10. **NO REASON TO REPLAY A CLEARED SECTOR** beyond stars.

### What changed

**HEAT (`G.heat`, 0-100) - the run's own difficulty curve and reward loop.**
It climbs while you boost (+9/s) or hold a combo (+1.6/s), jumps on near misses
(+4 + chain x1.6), nitro pads (+9) and checkpoints (+22), and bleeds at 3.4/s
when you coast. `heatMul()` = 1 + heat x 0.017 multiplies the distance tick,
orbs, near misses, checkpoints and nitro pads (x1.0 -> x2.7). Four tiers
(25/50/75/100) fire a banner, a chime, a flash, shards and a shock ring; at
max heat the spawn gap shrinks 22 %, so risk costs traffic as well as paying
score. Heat feeds the music (`AU.heat`). **Crashing dumps it** and pops
"HEAT LOST nn% PEAK" (problem 8). HUD: a heat gauge inside the score plate with
a live multiplier that goes white-hot and pulses at 100 %.

**LIVE OBJECTIVES (problems 3, 10).** `badgeDefs()` now returns progress text
for every badge and the third badge is REDLINE (reach max heat) instead of
CLEAN, so the heat system is chaseable. The HUD renders the three sector
challenges as chips that tick live (ORB RUN 7/57, CHAIN x4 x2, REDLINE 35 %),
chime + gold pop + 800 pts the instant one lands. They still save to
`SAVE.obj[si]` and still show as pips in the sector grid.

**THE BOOST VFX IS REBUILT (problem 1).** The 3D bars are retired - verified by
shooting with them at zero opacity: the frame is clean and the grade shader's
radial warp already sells the speed. Boost now gets `#speedfx`, screen-space
radial spokes masked so the middle of the frame (car, sun, road) stays clean,
plus the existing FOV kick, chromatic aberration and cyan vignette.

**THE CAR GOT ITS BACK LIGHT (problem 4).** `backLight` 0.30 -> 1.15 raking the
tail face, wing endplates and diffuser from behind the lens. The car finally
has a value structure from the only angle the player sees.

**HAZARDS POP AGAIN (problem 5).** Orb core 1.25 -> 0.72 emissive and a cooler
hue, halo 0.30 -> 0.17, ground pool 0.30 -> 0.13 and smaller. The orange gates
and red mines are now the brightest things on the road.

**LAYOUT (problems 6, 7).** Pops moved to the right gutter (16 % / 36 %) with a
four-slot stack so two never print on each other, clear of the banner and the
sun. The chip row wraps inside a 300 px column.

**RESULT PANEL (problem 9).** Fifth stat: PEAK HEAT, next to score / orbs /
distance / chain.

### Verified
Zero console errors on: the menu and the unlocked 17-cell grid, launch, boost,
Sector 14 Minefield with autopilot (247 m, ended by a seeker mine), the death
panel, the win panel, the heat tier banners and the live objective chips.

### Still weak - start here next round

* **THE CAR IS STILL NOT GOOD, ONLY LESS BAD.** The back light fixed the value
  structure but from the chase lens it is still a small dark wedge with two cyan
  bars; it is ~15 % of the frame height. It needs either a closer lens or a
  livery-driven emissive wash along the chines.
* **HEAT HAS NO WORLD PRESENCE.** It is a number in the HUD and a music
  parameter. At max heat the world should look hotter (trail colour, road rim
  light, a red horizon pulse) - right now you cannot see it from the cockpit.
* **NO SECTOR-SPECIFIC REWARD.** The three objectives are the same shape
  everywhere; nothing says "you cleared a minefield".
* **THE ROAD STILL REFLECTS NOTHING** (open since R17) and the off-road grid
  still ends abruptly at the guard rail.
* **CHECKPOINTS STILL HAVE NO STAKES** (open since R14).
* **The heat decay is untested at 1.5x/2x game speed** and Zero Hour (7.2 km)
  has still never been played end to end.
* **Touch controls were not re-tested** after the HUD gained the heat gauge and
  the objective column - the left column is now much taller.
