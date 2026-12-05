# Sheepdog Round-Up - round notes

## Old rounds (summarised)
- **R1/R2**: voxel meadow, 12 flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky dome, clouds,
  distant farm, glass HUD + minimap, hearts / BAA / dust on penning.
- **R3 - R7**: 13 levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake / vignette / toasts, `#all`, save.
- **R8 - R12**: the bull, golden fleece, the gale, levels 11-13, the ground
  detail FRAGMENT SHADER, `camClear()`, prize-ewe rosette, tree band.
- **R13/R14**: the magpie (steal minigame), THE RALLY, levels 14-16, dog coat pass.
- **R15/R16**: playthrough polish, THREE-QUARTER chase rig, one-press-to-play,
  THE CALL, minimap wedge, level-select tags.
- **R17**: VISUAL PASS - split-tone grade, palette, bloom, fog, chase-rig axis fix.
- **R18**: THE CREEK (sheep will not cross water, the ford is the only way),
  levels 17-18, the dog rebuilt structurally, sprint streaks, win camera.

## Round 19 (this round) - focus: fun and depth
Shot log: title, brief, a full autopilot playthrough of round 1 (win), round 18
creek playthrough, levels 9/10 night, the bark, the CALL, the level select before
and after, the coat rack, the HURRY state, the win card with a coat unlock, the
fail card. **Zero console errors in every pass.**

### The 10 worst problems found this round
1. **The endgame stalled and the round could die.** An autopilot penned 5 of 6 on
   round 1 and then could not finish for 40 s. Cause found: every "go home" force
   (rally, anti-stall homing, the gateway funnel) aimed STRAIGHT at the gate
   centre, so a sheep beside or behind the yard shoved itself into the outside of
   the pen wall and stood there.
2. **The flock was still one popcorn blob** (open since R18). Same scale, same
   cream, same brown face, and half of them had no mark at all - and the mark
   that existed was a flank patch you cannot see from a camera that is always
   ABOVE the animal.
3. **No reward for clearing old rounds.** Stars were a number on a card; nothing
   changed, nothing unlocked, so there was no reason to go back.
4. **Level-select tags were truncated** ("BULLS·STORM…") - the open R18 item.
5. **Dead ground.** The pen can be 67 m from the flock at 7.6 m/s, so a third of
   a round was jogging across empty grass with nothing to look at or do.
6. **The last 30 seconds looked exactly like the first 30.** Only the clock
   changed; no colour, no sound cue, no frame treatment.
7. **The CALL was a blue bug.** Saturated blue rings plus a "COME ON!" sprite on
   EVERY loose sheep, so three of them stacked into one unreadable ice-blue smear
   over the flock.
8. **The level-select card overflowed the screen** once content was added - the
   title was cut off the top and the buttons fell off the bottom.
9. **A new coat arrived with no announcement** (found while building 3).
10. **No dev way to reach the end of a round**, so the clock, the fail card and
    the late-game pacing could not be tested at all.

### What changed
- **THE GATE WAYPOINT (fixes 1).** One new function `gateAim(x,z)`: in front of
  the fence line it returns the gate, otherwise the near corner of the yard. The
  rally, the anti-stall homing and a NEW funnel branch (within 12 m of the pen
  from any side) all route through it, so the flock walks AROUND the pen instead
  of into it. Measured: the same autopilot that stalled at 5/6 for 40 s now
  finishes round 1 in **17.5 s**. The rally also gets +50% pull under 45 s.
- **SHEEP IDENTITY (fix 2).** Every ewe is marked now: a coloured EAR TAG (the
  first mark that is actually visible from above), a flank patch, and a coloured
  TAIL FLAG. Plus four face colours (black / brown / grey / dark brown) and the
  size spread widened from 0.76-0.96 to 0.70-1.04, lambs 0.58-0.70.
- **DOG COATS - the replay hook (fix 3).** Four coats bought with total stars,
  three of them with a real perk: Trial Dog (0), Working Dog (10, +15% stamina
  recovery), Show Dog (26, bark cools 20% faster), Champion (44, +10% long-run
  speed). A coat rack sits on the level select, locked ones show the star cost,
  the chosen one recolours the dog's bandana, and the pick is saved. The win card
  announces a coat the moment it unlocks, with a fanfare and a confetti burst
  (fix 9).
- **OPEN GROUND (fix 5).** With no loose sheep within ~15 m the dog breaks into a
  long run (+26%, more with the Champion coat), with a dust trail and kicked
  grass so the speed reads. The dead ground is now a sprint, not a tax.
- **HURRY (fix 6).** Under 30 s: a breathing ember rim over the whole frame, a
  HURRY band under the clock, a two-note warning and a toast. (The music tempo
  and the heartbeat already existed under 30 s / 10 s.)
- **THE CALL is gold, not blue (fix 7)** - the same colour as the rally beacon -
  with gold sparks and ONE shout on the nearest sheep instead of three stacked.
- **Level select rebuilt (fixes 4, 8).** Tags wrap instead of clamping, cards are
  tighter, and every card now fits the viewport (`max-height:94vh`, scroll).
- **`window.__clock(secondsLeft)`** dev hook so the endgame is testable (fix 10).

### Still weak (honest list for round 20)
- **Round 1 is now too easy.** The bot finishes it in 17.5 s against a 72 s par,
  so 3 stars is free. The pars and the per-level time limits need a re-tune pass
  now that the endgame actually works - probably par 40 s on round 1 and a
  tighter curve, plus a reason for the early rounds to be interesting (the first
  four rounds are still just "herd the white blobs").
- **The late rounds are brutal in a different way**: the autopilot penned 0 of 16
  on round 18 in 50 s because the flock scatters into four corners. 16 head may
  be one too many; the flocking cohesion needs to scale with head count.
- **The coat colour is nearly invisible from the chase camera** - the bandana is
  at the throat and the camera is behind and above. The unlock needs a bigger
  visual (collar, ear tags, a saddle patch) or players will not feel it.
- **The bull is still a dark blue-black box** that reads as a plastic bin, and
  the trees are still five species of green broccoli.
- **Night rounds (9-16) are still murky**; no lantern on the dog, no lift on the
  sheep emissive under a full moon.
- **No combo meter.** The chain counter is text only; there is no decaying
  multiplier bar, so the score loop has no visible tension.
