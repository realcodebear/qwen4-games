# Sheepdog Round-Up - round notes

## Old rounds (summarised)
- **R1-R7**: voxel meadow, flocking sheep, pen + gate + race walls, bark /
  scatter, stamina, chase camera, Web Audio. ACES + bloom, sky, clouds, glass
  HUD + minimap. Levels with a curve, rams, crows, wolves, lambs, prize sheep,
  mud, chain bonus, hit-stop / shake, `#all`, save.
- **R8-R14**: the bull, golden fleece, the gale, ground FRAGMENT SHADER,
  prize-ewe rosette, the magpie steal minigame, THE RALLY, THE CALL.
- **R15-R22**: THREE-QUARTER chase rig, one-press-to-play, minimap wedge,
  level-select rebuild, gate waypoint, per-sheep identity, DOG COATS, HURRY,
  crowd rig, gauge tracks.
- **R23-R26**: THE FOX + den, hay bales + trough, sprint as a resource, the
  8x3 level grid; BONUS GOALS, flock variety, the mill; collie-proportion
  dog, canopy occlusion, chain countdown; sprint as a 6 s tool, dog tracks
  the nearest ewe, 11 m leash, bark reacts on the press frame.
- **R27**: afternoon sun, mown bands, fog, cream ruff, one-curve tail, one
  HUD palette, night fixed.
- **R28**: THE GUARD DONKEY (the first anti-player mechanic: its patch calms
  the flock, BARK to move it) + THE SCARECROW (no-go island), rounds 23-26,
  sward carpet fix, night elevation, fleece rebuilt, grid minmax(0,1fr).

## Round 29 (this round) - focus: FUN AND DEPTH
16 shots: title, first seconds, play, pause, donkey level from spawn and at
5 m (ring before/after recolor), a bark that moves the donkey (goal tick),
milestone toasts mid-round, one-head-left rally, win card (x2, with NEW BEST
ribbon), fail card, level select unlocked + locked, a keyboard play pass.
**Zero console errors in every pass.**

### The 10 worst problems I saw this round
1. **The endgame had no moment of its own.** The last three head got the same
   "LAST 3" toast and the same pull as everything else; the run-in felt like
   the rest of the round, only longer.
2. **The donkey's calm was invisible.** A sheep could stop dead for no visible
   reason - the calm mote was sub-pixel at 20 m and nothing named the cause.
3. **The scarecrow's no-go line was invisible from the dog's side.** The flock
   bounced off an unseen edge in the near field.
4. **Beating your own best time changed one word** on the win card ("New best
   time!") - the strongest replay hook in the game had no celebration.
5. **Locked level cards were grey voids** (open since R23) and the padlock was
   an emoji that renders as nothing in headless Chrome.
6. **Milestones felt like any other pen.** First 3 home, halfway and the last
   head all fired the same chime as head #1.
7. **The score gain never appeared in the world** - only in a toast you may
   not be reading; the pen itself paid silently.
8. **The clock never counted down.** HURRY band at 30 s, then silence to 0.
9. **No par reference during play** - you only learned you missed the third
   star on the win card.
10. **The win state was a state change, not an event** - no hit-stop, no shake.

### What changed
- **THE RUN-IN GETS ITS OWN GEAR (1).** At two loose: a "FINAL HEADS!" banner,
  a chime and a shake; the rally pull goes to x1.4 and every rallied ewe drags
  a gold sparkle wake, so the last head leaves a lit trail you can follow.
- **THE CALM IS NOW NAMED (2).** A dashed warm-gold ring is painted on the
  grass around every guard donkey (breathes while it guards, vanishes when
  spooked), the first ewe caught in a patch pops "calm...", and a HUD chip
  says "a guard donkey is holding your flock - BARK it". First version was
  cool blue and read as a stream; recoloured to the game's gold.
- **THE SCARECROW LINE IS PAINTED (3).** A dark trampled soft-patch disc the
  size of the no-go zone sits under every straw man.
- **NEW BEST TIME IS AN EVENT (4).** A gold ribbon on the win card ("beaten by
  N.Ns"), a three-note fanfare, an extra confetti shower and a shake - only
  when a real record fell, not on a first clear.
- **LOCKED CARDS ARE CLOSED GATES (5).** Dusk-tinted parchment, faded content,
  a CSS-drawn padlock and a "win round N" chip naming the key.
- **MILESTONES (6+7).** First 3 home +100, halfway +150, "ONE MORE HEAD!":
  each with banner, chord, confetti, shake/hit-stop - and every pen now pops
  its "+gain" in the world as well as the toast.
- **THE CLOCK TICKS (8).** One dry woodblock per second under 10 s, rising in
  pitch for the last three.
- **THE PAR TICK (9).** A white tick on the clock bar marks the par moment -
  when the fill drops under it you are chasing the third star.
- **THE WHISTLE LANDS (10).** winLevel now fires 0.22 s of hit-stop and a hard
  shake before the card.
- Test aid: `#lvN` in the URL jumps straight into round N (kept).

### Still weak (honest list for round 30)
- **The mid-frame is still empty** - no trodden lanes near the working area,
  no foreground props (open since R28).
- **The dog is still a black blob at speed** - the R26 mask helps standing
  still, but at full sprint the cream stripe smears; the red tail tip still
  reads as a nub from directly behind.
- **Camera-in-canopy** relies on the R25 opacity fade; a fast pass under a
  dense canopy still flashes opaque leaves across the lens.
- **Flat Lambert everywhere** - the single biggest remaining render win.
- **Bonus goals are still generic picks**, not tuned per round; "Score 2500"
  on a 6-sheep warm-up is nearly free.
- **No flock queue at the gateway** - two ewes can still deadlock on the gate.
- The donkey ring is a big flat disc; on slopes it can clip the ground.
- **No new content this round** - rounds 27+ are all R28 mechanics remixed;
  the next fresh idea (a mechanic that is neither scatter, steal nor calm)
  is the biggest fun lever left.
