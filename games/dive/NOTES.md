# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (PERFECT = dead centre = 2x), BURN the jet pack for 2x points, grab gold coins to refill
the jet, ride updrafts, dodge crows / storms / whirlwinds / **hunter drones** / **laser sweeps**,
grab **overdrive cores**, pop the chute, stick the bullseye on the beacon pad.
13 drops + SKY RUN (endless) + **CHAIN** (new mode), 1-3 stars + S/A/B/C rank, 4 suits,
endless top-3 leaderboard, `#all` unlocks all.

## Round 8 — focus was NEW CONTENT, plus the playability bugs it exposed

### The 10 worst things I saw (start screen, first 10 s, mid-fall, chute, result)

1. **THE WHOLE GAME WAS A TOP-DOWN MAP.** The rig looked 38 deg down on a 36 deg half-lens, so the
   horizon sat 2 deg ABOVE the top of the frame. Every screenshot was 100% green field; six rounds
   of "the ground looks flat" were really "you are never allowed to see the sky".
2. **THE AIM CONTROL IS BACKWARDS.** The mouse was a camera-relative *stick* (screen-up = away),
   but every gate and the pad are BELOW the player and therefore drawn BELOW him. The natural
   gesture — point at the thing — pushed you the wrong way. This is the root cause of the terrible
   gate counts and the missed landings.
3. **LANDING ON THE PAD CRASHED.** PAD_HIT tested 12 m from the CENTRE of an 11 m deck on a 13 m
   base: touching the rim was a fail. Test runs kept finishing ~14 m short of a star.
4. **THE PAD WAS NEVER ON SCREEN** during the 7 s finale, and it sat 26-52 m off the last gate, so
   the finale was a 200 m scavenger hunt over open fields with no target in frame.
5. **COINS: 0 collected in four rounds of testing.** They were strung up to 10 m off the leg with a
   3.6 m pickup radius, so the whole jet economy never fired once.
6. **THE CHUTE FILLED HALF THE FRAME AND HID THE CHARACTER.** The canopy is a child of the 2.6-scaled
   hero, so a "normal" canopy is a 15 m beach ball 25 m from the lens.
7. **HUD COLLISIONS**: the combo chip sat exactly behind the touchdown chip; the big banner landed
   on the SKY RUN / CHAIN clock chip; 15 levels in a 4-wide grid ran off a 720 px screen.
8. **THE GATE COLUMN PILED UP** at the bottom as 4-5 overlapping orange hoops you could not parse.
9. **NO AUDIO BED, NO FRAME-TIME READOUT** — four rounds of notes said so; neither existed.
10. **THE START CARD WAS A PLAIN CREAM RECTANGLE** with no picture of the game, and the hazards
    (crows/storms/whirlwind) are still small red rings that read as dots at 60 m.

### What I changed

**NEW CONTENT (the round's brief)**
- **HUNTER DRONE** (`makeDrone`, levels 10/12/13/∞/CHAIN): quad-rotor with spinning discs, an eye
  that goes from amber to red on lock, a hazard ring, a laser SIGHT line and a lock-on chirp.
  It patrols a home point, notices you inside 74 m and chases at 9-13.5 m/s — well under your
  31 m/s, so the counter-play is a hard corner. Contact hurts and it scatters away (no chain kills).
- **LASER SWEEP** (`makeLaser`, levels 11/12/13/∞/CHAIN): a rotating bar around a floating emitter.
  A TIMING hazard, not a placement hazard: fat red glow + hot core + a swept-zone ring so the
  danger area is planned. Emitters sit HALF A GAP below a gate (first pass parked them ON a gate).
- **OVERDRIVE CORE** (`makeOverdrive`, from drop 6, 2-3 in the endless modes): a detour reward —
  6 s of free jet, double points on gates and coins, gold vignette, gold combo chip, +5 fov,
  particle wash, fanfare.
- **3 NEW DROPS**: 10 Hunter Wing, 11 Laser Field, 12 Meltdown (drones + lasers), with Terminal Sky
  pushed to 13 and softened (5.5 m gates, 25 m/s). Old levels 1-9 are untouched.
- **NEW MODE: CHAIN** — 16 s on the clock, every gate +1.15 s (+1.67 on a PERFECT), every coin
  +0.4 s, every MISS -1.0 s. Score targets 4k / 9k / 16k. The clock is the only enemy; it is the
  "one more try" mode the game did not have. Unlocks at 20 stars.
- **A music bed** (`musicTick`): a two-oscillator arpeggio + bass pulse that speeds up with fall
  speed and adds a square blip during overdrive. Plus lock-on chirps, laser hum, chain chimes.
- **FPS readout** (press **F**) — first time the game can be measured.

**THE FIXES**
- **Camera**: FOV 72 -> 79, rig from 38 deg down to ~30 deg (back 31, up 14, look -9). The horizon,
  the hills and the cloud decks are finally in frame and a gate 25 m straight below is still
  comfortably inside the bottom of the frame. (First attempt was 26 deg — too shallow: the bot's
  gate count fell from 16/24 to 7/24 because the gates left the frame. 30 deg is the sweet spot.)
- **AIM REWRITTEN** to point-at-the-ground: the mouse ray is cast onto the horizontal plane at the
  player's altitude, so you aim AT the gate/pad and the kid flies there. Only the top ~12% of the
  frame (above the horizon) has no hit and it saturates along the view direction. First full win
  of the project came out of this change.
- **PAD_HIT 12 -> 15** (the base, not the paint), landing tiers 4.5/9 m, crosswind 1.7+.26/level,
  chute pops at 76 m instead of 86 and drifts at 13.5 m/s instead of 10.5 (8 s -> 5.6 s finale).
- **Pad placement**: 16-32 m off the last gate instead of 26-52, plus a mint **edge chevron** with
  the pad direction whenever it is off screen.
- **Coins**: strung down the MIDDLE of the leg (±0.8 m) and a 16 m **magnet** pull, 5.5 m pickup.
  4 coins per run on drop 1 now, first time ever.
- **Chute**: scaled to 0.62/PSC and the rig pulled back to 33 m at eye level, so you see the kid
  UNDER his canopy instead of a beach ball.
- **Gate column**: only 3 hoops exist, the third at 22% opacity.
- **HUD**: combo moved to bottom:160 (clear of the touchdown chip), banner to top:24% (clear of the
  clock), level grid 5 wide so 15 cards fit, CHAIN/SKY RUN get their own labels.
- **Menu key art**: a canvas strip (kid, three gates, coin, crow, pad) on the start card.
- **Player** PSC 2.3 -> 2.6 (he was a 30 px speck on the wider lens).

### Still weak (start the next round here)

- **THE AIM REWRITE IS UNTESTED BY A HUMAN.** It is correct in principle and the bot finally wins,
  but "point at the ground" may feel too direct/floaty compared to a stick. If it feels bad, the
  knob is the 46-unit aim clamp and the 2.2-unit dead zone.
- **PERFECT count dropped** (1/16 on drop 1 with the new aim): the bullseye ring is 0.4*R and the
  magnet/assist now overshoots. Worth a look at the assist strength.
- **Drone and laser VFX are still basic** — a drone is a box with discs, a laser is a bar. No
  rotor blur, no beam impact sparks, no shadow on the ground.
- **CHAIN is untuned**: the autopilot died at 4.9 s because it misses everything; a human number is
  a guess. +1.15 s/gate may be too generous or too cruel.
- **Levels 1-3 are still a pushover** and the scoring is still silly (20k on a normal drop vs a 7k
  SKY RUN 3-star target). Untouched for three rounds.
- **The whirlwind is still the weakest hazard** (five rounds now).
- **No touch steering test**, and `window.__dbg()` is still in the file — keep it (it now also
  reports clock/over/chain).
- **The end cinematic still orbits a subject that is small in frame**; the pad is often off shot.

Old rounds, still true: shockwaves are camera-facing rings; the camera rig must stay a shallow-ish
look-down or the gates leave the frame; the menu backdrop is a low orbit looking up the column and
must not go back to looking down; do not re-enable the speed streaks; the OFF-LINE warning must stay
driven by the aim point and must not fire before the 1.6 s grace; the ground texture and far hills
are done — do not "improve" the palette again.
