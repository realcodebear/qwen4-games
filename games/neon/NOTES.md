# Neon Drift - iteration notes

## Round 21 - focus: bugs, controls, camera, game feel (first 10 seconds)

### Older rounds, condensed
* **R5-R9** - hero car rebuild, engine trails, sector palettes, combo, shield /
  overdrive / magnet pickups, near-miss chains, the lane threat strip, touch.
* **R10-R12** - car proportions, art direction, two-tone deck, tail light bar,
  wet asphalt.
* **R13-R14** - the sweeper, tractor beam, interceptor, nitro pads, checkpoints,
  reactive music, tamer bloom.
* **R15-R16** - hazard chevron bug, wreck camera, car readability, filled first 10 s.
* **R17** - the sun, the ridge + two city bands, hover pods, HUD plates.
* **R18** - seeker mines, plasma sentries + lances, three new sectors, the
  featured-threat system, speedometer fix, threat-strip range bars.
* **R19** - the heat economy, live objective chips, boost VFX rebuilt as
  screen-space spokes, the car's back light, hazards de-bloomed, HUD layout.
* **R20** - objectives actually tick (`objT -= dt`), hazard density guaranteed
  every 62 m, heat made earn-able, camera moved in, HUD decluttered, `#auto`
  /`#gates`/`#boost`/`#heat` review flags.

### The 10 worst problems found this round (all from screenshots, not guesses)

1. **THE FIRST FRAME OF A RUN WAS CROPPED.** The chase lens cranes +2.25 m in the
   menu and damps back at 10/s, so for ~0.3 s after LAUNCH the camera sat 2 m too
   high and the hero car was sliced in half by the bottom edge. That was literally
   the first thing every player saw.
2. **THE CAR WAS STILL A HOLE IN THE ROAD.** Every livery hull colour was darker
   than the tarmac (VIOLET `0x1b1c48`), so the tail and rear deck - the only
   surfaces the chase camera ever sees - rendered near-black. Six rounds of notes.
3. **THE SPEEDOMETER WAS A LIE ABOUT THE FEEL.** Sector 1 cruised at 139 km/h and
   the 1.3 s launch nitro threw you to 249 and then took it straight back away:
   the opening ten seconds were a *deceleration*. Measured with the new probe:
   249 -> 178 -> 144 -> 139 -> 141 km/h.
4. **THE LENS DID NOT COMMIT TO A LANE CHANGE.** It tracked the car at 94 % and
   lagged at 17/s, so a dash still read as the car sliding sideways under a
   static camera - the one control you press forty times a minute.
5. **THE GATE WARN STRIPE FLOODED THE FRAME.** A 22 m orange stripe parked 11.6 m
   in front of every barrier ran straight under the car, so passing a gate
   painted the bottom third of the screen orange. It looked like the road you
   were driving on was on fire.
6. **POPS PRINTED THEMSELVES OVER THE SUN.** Three teach banners fired in the same
   second as the launch nitro and stacked into unreadable soup at the vanishing
   point ("SWERVE - OR JUMP IT" / "DODGE SIDEWAYS" / "OBJECTIVE ORB RUN").
7. **THE LANE THREAT STRIP WAS 8 PX TEXT AND 11 PX SLOTS** - 190 px of a 1280 px
   frame spent on the only thing that tells you WHERE to steer, smaller than the
   noise around it, with no indication of which lane you are in.
8. **THE BOTTOM THIRD OF THE FRAME WAS DEAD TARMAC.** Everything below the car is
   road the camera has not reached yet, and it was one flat violet value with no
   motion in it. Nothing in it moved, so the frame read as empty.
9. **THE MENU HERO CAR WAS NEVER ON SCREEN** (open since R7): craned 2.25 m and
   pulled back 5.4 m parked it under the bottom edge of the sector panel.
10. **THE REVIEW TOOLS THE NOTES CLAIMED DID NOT EXIST.** `window.DBG` was never
    defined, so shot.mjs `auto:` died with "Cannot read properties of undefined"
    and nothing could be measured without a human.

### What changed

**THE LENS SNAPS ON LAUNCH (1).** New `snapCam()` puts the camera at the driving
pose, the right distance and the right FOV the instant LAUNCH or Sectors is hit.
Verified frame-by-frame: the car is whole in the first captured frame.

**THE CAR HAS A VALUE (2).** Livery hulls are two stops lighter (VIOLET
`0x30359a`), the hull emissive is a real colour at 0.62 instead of a shadow, and
the rear deck - the largest surface on screen - now carries two chevron blades
plus a spine stripe as livery. The car reads as a painted machine, not a silhouette.

**THE SPEED CURVE IS MONOTONIC AND FAST (3).** Cruise floor 28 -> 35 m/s
(+25 %), launch nitro trimmed 30 -> 22 so it is a punch instead of a spike you
fall out of, boost +38. Sector 1 now opens at 180 km/h and climbs to 205; boost
hits 330. Beat spacing is scaled by ground speed (`clamp(speed/33,1,1.34)`) so the
reaction window did not shrink - the test autopilot still clears all 900 m.

**THE LENS DRIVES WITH YOU (4).** Lane tracking 0.94 -> 0.975, follow rate
17 -> 23/s, camera kick 0.55 -> 0.95, shake on a dash 0.14 -> 0.20.

**HAZARDS ARE READABLE WITHOUT SETTING THE ROAD ON FIRE (5).** The approach
stripe is 22 m -> 13 m, parked closer to the barrier, at 0.30 -> 0.17 alpha.

**THE HUD STOPPED SHOUTING OVER THE WORLD (6, 7).** Pops moved to the right-hand
gutter *below* the skyline with 48 px slot spacing and a solid plate; teaches are
suppressed for the first 70 m of a run; the threat strip is ~45 % bigger with a
lit slot (not a 6 px caret) marking the lane you are in; the live objective
column is 13 px on a brighter plate with white numbers.

**THE DEAD TARMAC MOVES NOW (8).** A fine 2 m ruling that only exists inside
26 m whooshes past the lens, and the existing 4 m / 16 m rulings are hotter.

**THE MENU HAS A HERO CAR AGAIN (9).** Lens crane 2.25 -> 0.55 m, pull-back
5.4 -> 2.3 m, lateral slide -1.7 -> -5.0 m: the car now sits clear in the
right-hand gutter beside LAUNCH.

**THE GAME IS MEASURABLE AGAIN (10).** `window.DBG.st()` returns mode, distance,
km/h, boost, nitro, lane, heat, score, orbs and the distance to the nearest
hazard; `window.DBG.auto(on)` drives the autopilot. Problems 3 and 10 were found
with it.

### Verified
Zero console errors on: the menu (locked and `#all`), the first frame of a run,
launch, lane changes, jump, boost, pause, mute, a full autopilot run of sector 1
to a 3-star win, a crash and the death panel, retry, and `#gates`.

### Still weak - start here next round

* **THE CAR STILL READS AS A BATHTUB.** Much better lit, but the silhouette from
  the chase camera is a wide trapezoid with a wing on it. It needs a narrower
  tail, visible rear wheel/hover pods and a canopy that steps UP rather than
  sitting as a hump.
* **THE BOOST IS STILL MOSTLY A SCREEN EFFECT.** FOV + warp + streaks all work,
  but the CAR itself barely changes - no engine flare, no body compression, no
  light throw on the road behind it.
* **HAZARD READABILITY BEYOND 200 M IS STILL WEAK** (open since R20): the city
  towers and the sun sit right behind the vanishing point.
* **THE OFF-ROAD IS STILL A VOID** (open since R17) and **THE ROAD STILL REFLECTS
  NOTHING** - the "wet asphalt" is a shader fake that only shows up near the
  horizon.
* **THE CITY WINDOWS ARE STILL CONFETTI** - large multicoloured squares that
  compete with the gameplay objects.
* **CHECKPOINTS STILL HAVE NO STAKES** (open since R14).
* **The +25 % speed has not been played by hand.** The autopilot clears sector 1
  fine, but a human dodging at 180-205 km/h with a 1.3 s reaction window may find
  sector 1 harsh. Worth a hands-on pass before shipping.
* **Zero Hour (7.2 km) and Time Attack have still never been played end to end.**
* **Touch controls were not re-tested** after this round's camera and HUD changes.
