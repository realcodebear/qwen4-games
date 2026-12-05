# Marble Labyrinth — iteration notes

## Round 20 (full-playthrough polish: the dog, the night, the score)

### The 10 worst things I saw when I started this round
1. **The hound was a metal pebble.** One sphere, one amber stud, four brass studs.
   From the game camera on a busy plate it read as a spare marble lying on the wood.
   The scariest thing in the cabinet was the least visible object in the frame.
2. **The leash was invisible.** Amber dashes at 0.24 opacity painted on amber wood.
   The board's own hint says "the painted ring is a hound's reach" — there was no ring.
3. **"The Long Night" was not night.** 20% key + 18% environment + ACES + bloom is a
   fully lit plate with a white blob on the marble. Board 68 looked like board 12.
4. **The live run score opened at ~2,150 and drained.** "RUN SCORE 2,155" one second
   into a run read as a bug, and a +220 gem was a rounding error on a number the player
   had done nothing to earn.
5. **Two different 3-star times on screen at once.** The header said "3★ UNDER 24S",
   the par bar under it said "3★ UNDER 26S" (par3 vs the raw star threshold).
6. **Gems read as flat cyan blobs.** The additive glint sprite and halo were hotter
   than the faceted crystal behind them, so the one collectible had no shape.
7. **Level cards did not show the dogs.** Five hound boards (63-69) looked like plain
   plates in the grid; the one threat with no schedule was invisible in level select.
8. **The cutter had no tell** (open R19) — it picked its intercept silently.
9. **The score panel gave a total with no source** — you could not tell what to chase.
10. **Board 1 still felt aimless and the bot could not finish it in 53 s**, with star
    thresholds that have been guesses since round 3.

### What changed
**THE HOUND IS AN ANIMAL NOW (1, 2).** The sphere is gone. The rig is a low iron
ellipsoid, a chest, a head, a coned snout, two pricked ears, four legs on a real walk
cycle (leg lift + swing keyed to its own speed), a swinging tail, a brass collar, and
TWO eyes with an additive glow sprite over them. It YAWS into its heading with a
shortest-arc lerp, leans into the turn, bobs on the gait, and crouches (body and head
drop, eye flares) through the R19 telegraph instead of squashing a ball. Cutters' eyes
and glow are VIOLET, chasers amber, so the two kinds are tellable at a glance (8).
Scale 1.22x, lighter fur so it catches the lamp. The leash dashes are now burnt red
("#d0402a") at 0.38 — 0.5 on the dark boards — and pulse to 0.6-0.76 while hunting.

**THE NIGHT IS NIGHT (3).** Dark boards: key/rim/fill 20% -> 5.5%, hemi 30% -> 10%,
environment 0.18 -> 0.045, the desk glint light off, lantern 46 -> 60 at a tighter
decay. Board 68 is now genuinely a plate you read in bursts from a lantern, and the
dogs are two pairs of eyes on the ring.

**THE SCORE IS EARNED (4, 9).** The HUD number is now the points you have actually
taken on the plate — gems x combo, trick points, minus 70 per drop — starting at 0 and
going UP. The finish panel shows the split: "earned 480 + bonus 1,690 = 2,170". The
final score (and the best-score save) still pays the 1000 base, the time bonus and the
clean-run bonus, so nothing about the old medals or best times changed.

**ONE SET OF THRESHOLDS (5).** The par bar ticks, the bar label and the header star row
now all quote par3/par2. No board shows two different gold times any more.

**GEMS HAVE A SHAPE (6).** Glint 0.9 -> 0.5 opacity at 0.46 scale, halo 0.4 -> 0.2 at
0.8 scale. The faceted crystal, its contact shadow and its ring are what you see now.

**CARDS SHOW THE DOGS (7).** drawThumb paints the leash ring (dashed, tinted, with a
faint fill) plus a small dog silhouette with ears and two eyes; amber for a chaser,
violet for a cutter. Boards 63, 64, 66, 67, 68 and 69 are identifiable in the grid.

**NEW BOARD — 69 The Hunt Check** (69 boards total, all open, no locks).
Two belts cross the plate in a "+" (they run you fast and on rails), a bellows rakes
the middle lane sideways for free, and THREE dogs come off their posts: two chasers at
the ends of the belts and a CUTTER that waits for a pack-mate to commit. The cup is
sealed until all three gems — including one in the middle of the cross — are taken, and
there is a 150 s clock. Verified: `__M.sweep()` = **69 boards, 0 errors**; played and
shot at 1280x720; gems/belts/gust/dogs all render and the HUD counts them.

### Verified with shot.mjs this round
menu at 1280x720 and 1000x640 · board 1 start, played, and WON (panel + new score
split) · board 63 with the new dogs and leash · board 68 dark · board 69 built, played,
shot · `sweep()` 69 boards 0 errors · **zero console errors on every shot**.

### Still weak (honest list for round 21)
- **Star times are still unmeasured guesses**, and the in-page bot is worse than useless
  on the dog boards: it walks into leashes with no idea they exist and jams on a
  waypoint on board 1 (53 s, never reached the cup). Measuring the thresholds needs a
  hound-aware bot — a leash cost in its BFS — and that is still the single biggest
  unmeasured thing in the game.
- **The dogs are better but not yet characters.** At board scale they read as a small
  animal; a growl animation, a shoulder hunch before a lunge, and a visible chain line
  from the post to the collar would sell them. The chain itself is not drawn.
- **The cutter still has no committed tell.** Its eyes are violet, but the moment it
  picks an intercept is silent — a painted arc to the intercept point, or a second
  ring pulse, is the missing beat.
- **SLIP is still invisible as a system** (open R19): it pays +140 and pops a float,
  but nothing on the HUD says dodging is worth points.
- **No best-run ghost / replay** (open R15) — the strongest replay hook left.
- The goal cup is still a shallow brass dish rather than a cup you can see INTO, and
  the marble's own highlight blows to white on the dark boards (lantern 60 is hot).
- The grid at 1000x640 solves to 40px cards with 6px type: it FITS (measured: no card
  leaves the container) but the meta text is decorative rather than readable.
- Board 1's opening 10 seconds are still aimless: three shelves, one gem, and no
  reason to hurry until the par bar turns red.

### Earlier rounds (condensed)
- **R19** camera FOV 24 / elev 0.87, hound whisker routing + telegraph + SLIP, cutter,
  boards 66-68, rim specular blob fixed, card text wrapping.
- **R18** THE HOUND (leash + body check), boards 63-65, camera squareness.
- **R17** plate/shelf value split, low lamp, orbit-cup 61, three-arm 62.
- **R16** frame fitted at full tilt, brake, pickup magnet, roll dust, par bar, 59-60.
- **R15** board 1 rebuilt, THE NOTCH, 56-58, tray follows the plate.
- **R14** skim, seesaws, 54-55, camera aspect fit. **R13** flippers, 51-53, finale.
- **R12** three-value light split, ice/mirror, THE SWELL, 49-50.
- **R11** drive/drag, the vise, 47-48, bench rattle. **R10** mirror glass, brass
  console, 45-46. **R9** magnet coils, medals, live score, 42-44. **R8** mortars,
  camera follow, 39-41. **R7** rosette goal. **R6** grid fit. **R5** zone textures.
- **R4** pits, bridges, gates, wardens, wreckers, conveyors, sealed cups.
- **R3** bumpers, spinners, movers, ice, mud, gems, combos, audio, skins.
- **R1-2** the toy: plate, tray, PMREM env, tilt physics, holes, level select.
