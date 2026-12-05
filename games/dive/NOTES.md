# DIVE — notes

## Pitch
You ARE the falling object. Rocket-kid freefall down a column of sky: thread gates for combo
multipliers (PERFECT = dead centre = 2x, and 5 in a row = free OVERDRIVE), BURN the jet pack for
2x points, grab coins to refill the jet, ride updrafts, dodge crows / storms / whirlwinds /
hunter drones / laser sweeps, pop the chute (SHIFT flares), stick the bullseye on the beacon pad.
13 drops + SKY RUN (endless) + CHAIN. 1-3 stars + S/A/B/C rank + GOLD/SILVER/BRONZE score medal,
4 suits, endless top-3 leaderboard, `#all` unlocks all.

## Round 11 — focus was BUGS, CONTROLS, CAMERA AND GAME FEEL

### The 10 worst things I saw
1. **A DARK-RED SLAB CRASHED THROUGH THE WIN CINEMATIC IN EVERY TEST RUN.** Root cause found:
   `barn`/`roof` were allocated for 52 instances but only 40 got matrices, and `bale` for 90 with
   16. Un-written instances keep an IDENTITY matrix, so 12 white boxes + 12 red roof prisms + 74
   hay bales were stacked at the WORLD ORIGIN — and the pad is placed within 72 m of the origin.
   Five rounds of "something broken near the landing" was this one line.
2. **THE HERO HAD NO FACE.** The visor sat at z=.16 INSIDE a .55 helmet sphere that wrapped 81°
   down from the crown. Eleven rounds and the character was a featureless egg from every angle.
3. **NO SENSE OF SPEED AT ALL** (ten rounds). 3D line streaks failed five times (rain). At 400 m a
   field does not move on screen, so the frame was a still image of a map.
4. **THE CHUTE LANDING WAS ARITHMETICALLY IMPOSSIBLE WHEN YOU MISSED GATES.** 13.5 m/s over 74 m
   = 5.5 s of glide, 26 m/s of chute authority = 143 m. A player who missed 5 gates ends the fall
   150 m off the pad — a guaranteed crash with no way to recover.
5. **THE COMBO CHIP SAT BOTTOM-CENTRE**, directly on the next gate and directly on the landing
   reticle — exactly where the eye is.
6. **THE LEFT HUD WAS A PILE OF SIX WIDGETS IN TWO STYLES**, including a bare jet bar with a stray
   "JET PACK" pill hanging under it, and an OVERDRIVE chip printing the same number the combo
   chip was already printing.
7. **THE ALTITUDE COLUMN READ AS A STRIPED CANDY STICK**: a pale track with 29 grey ticks inside
   it, so there was no visible FILL at all.
8. **THE TOUCHDOWN POSE WAS `rotation.x = -1.3`** — the kid ended every drop lying face-down on
   the pad like a bag of laundry. That was the last image of the game.
9. **A CAMERA-FACING SHOCKWAVE RING WAS STILL PLANTED ON THE PAD AT LANDING** — the exact
   "giant vertical rainbow hoop" round 9 thought it had removed.
10. **CLOUDS SAT ON THE FIELDS.** The corridor-wisp and far-cloud loops had no altitude floor, so
    low puffs landed on the grass as white lumps of debris in most review frames.

### What I changed
- **`barn.count=40; roof.count=40; bale.count=16`** — the origin slab is gone for good.
- **FACE.** Helmet theta 1.42 → 1.08, visor pushed to z=.30 and made to protrude, plus two
  catchlights. The character finally reads as a character at 30 m.
- **SPEED WARP OVERLAY (new).** A half-res 2D canvas of 30 screen-space radial streaks anchored to
  the FRAME EDGES only (the middle third is always clear), alpha driven live by fall speed, boost
  and overdrive, off entirely under the chute. It is not the failed 3D line streaks: it cannot be
  mistaken for weather because it never covers the middle of the frame.
- **CAMERA 41 m → 33 m back, 13 → 11 up** (same 19° look-down, so the aim mapping and gate
  framing are untouched). The hero is ~25 % bigger and the fields foreshorten more.
- **CHUTE 13.5 → 9.6 m/s (6.6 flaring), chute authority x.85 → x1.02 (flare x1.45).** ~220 m of
  glide: still a fight, always winnable. The canopy is no longer slower than freefall steering.
- **LANDING CINEMATIC REBUILT.** It orbited 360° and spent most of the shot looking at the jet
  pack; it now sways ±40° in FRONT of him (+Z — the visor side; -Z is the pack, which is what the
  chase cam shows all game), closer and lower, subject offset 9 → 5 so he is not at the frame
  edge. New pose: upright, slight crouch, knees down, both arms up in a V (sign of the arm
  rotation matters — see the code comment).
- **`dustRing()` pool** — flat ground rings for anything that happens on the grass. The landing
  shockwave uses it now instead of the camera-facing `shock()`, and `landWave` is half the size
  and half the opacity (it used to wash out the bottom half of the win frame).
- **HUD.** Combo chip → bottom-left above the hint. Jet pack is now a real chip (label row + %
  readout + meter) matching the instrument language. OVERDRIVE chip deleted (duplicate).
  Altitude column: dark track, hot gold fill with a glow, faint mint gate ticks that light up.
- **Miss budget 11 → 6** (was 9 → 5). Measured: the follow-bot blew 4 misses in the first 7 s of
  drop 10 on a budget of 5. A budget that evaporates before you read the HUD is a wall.
- **Path line opacity .8 → .22, dots bigger.** The 1 px line was the most "glitch" thing in the
  frame — a hard pale scratch running through every gate.
- **Level select shows the medal** you earned as a gold/silver/bronze dot next to the stars.
- **Bloom tested and rejected.** The composer had been wired up for eight rounds and
  `renderer.render` was called directly, so it had NEVER run. I switched it on to check: the whole
  frame turned into a white smear, because this is a sunlit cartoon whose sky is already above the
  bloom threshold. Left off on purpose, documented in the code.

### Still weak (start the next round here)
- **I STILL HAVE NOT FIXED "IT LOOKS LIKE A MAP" AT THE ROOT.** The streaks and the closer camera
  help a lot, but the ground is still one huge sharp patchwork to the horizon. The real fix is
  probably aerial perspective that BITES below 800 m (fog near at ~.30 of far is too far away)
  plus fewer, larger field parcels near the drop. Nobody has had the nerve to touch the ground
  texture in five rounds.
- **THE NEXT GATE IS OFTEN OFF SCREEN.** Gates are 25 m apart and the rig is 33 m back, so a gate
  25 m straight down sits near the bottom edge and a lateral offset puts it out of frame entirely.
  The coral edge arrow covers it, but the frame should show the line.
- **THE CHUTE PHASE IS STILL THE WEAKEST 8 SECONDS.** It is now winnable and has the flare verb,
  but there is nothing to LOOK at: no ground features to line up against, and the pad is a small
  disc 150 m away with a chevron.
- **DRONE, LASER AND WHIRLWIND VFX ARE UNCHANGED** (round 8/9 leftovers).
- **NO AUDIO VERIFICATION AT ALL.** Eleven rounds; headless Chrome cannot hear it.
- **NO TOUCH TESTING**, and no narrow-viewport pass since round 8.
- **CHAIN AND SKY RUN ARE STILL UNTESTED.**
- **THE DIFFICULTY NUMBERS ARE STILL GUESSES.** The follow-bot is not a human; it threads 29/29 on
  drop 1 and blows the miss budget on drop 10. The truth is somewhere between and I cannot see it.

Old rounds, still true: `shock()` is camera-facing and must NOT be used for anything on the ground
(use `dustRing`); the camera rig must stay a shallow-ish look-down or the gates leave the frame;
the menu backdrop is a low orbit looking up the column and must not go back to looking down; the
OFF-LINE warning must stay driven by the aim point and must not fire before the 1.6 s grace; the
ground texture and far hills are done — do not "improve" the palette again; keep `window.__dbg()`
(follow bot needs `nscr`, `pad`, `chute`, `ended`).
