# SKYHOOK — grapple-swing the floating isles (marathon 22)

## Pitch
Hold the mouse to fire a hook at a gold ring, release at the bottom of the swing to sail on.
Chain swings across floating isles to the golden beacon before the countdown dies; grab orbs,
thread the CYAN SKY GATES, disarm STORM MINES, collapse VOID WELLS, skate the ICE RUNWAYS,
**time the ARC LANCES**, **detour for CHRONO SHARDS**, and survive skies that change the RULES.
WASD move, SPACE jump, Q/E turn camera, P pause.
**18 skies** (three named challenges each) + an ENDLESS "SKY RUN" that changes a rule every 400 m.
Test hashes: `#all` unlocks every sky, `#lose` drops the clock, `#win` jumps to the win panel.

## Round history (compressed)
- **R0-R5**: 6 levels -> pendulum rope -> star saves / level select / skins -> art pass -> pads,
  wisps, updrafts, drifting isles, ENDLESS mode; camera rewrite, score/flow, web-audio music,
  landing prediction, the correct PERFECT rule (bottom of the swing).
- **R6-R8**: generated 9-14-isle S-curved courses; sky shader + shader sun; SKY GATES, STORM MINES.
- **R9-R10**: perf (~800 -> ~60 draw calls), SKY FLOW meter, gate pillars + edge arrow, mine
  telegraph, 3 named challenges per sky; far-isle "mesa" rewrite, HUD declutter.
- **R11**: the hooked-camera rewrite, the crumble NaN, the sky-rescue reel-in, the establishing
  shot, the clock retune, HUD layout.
- **R12**: art direction — sky shader rewrite, lighting contrast, player ink outline, grade pass.
- **R13**: VOID WELLS, ICE SHELVES, the first four RULE MUTATORS, 3 new skies, endless escalation.
- **R14**: cloud deck rewrite, THE SKY LINE, wells as puzzle+goal+sound, ICE RUNWAYS + SKATE,
  3 more mutators (7 of 15 skies change a rule), the clock bites.
- **R15**: beacon beam and gate curtain de-white-walled, cloud sea as a floor, light rig -30 %,
  bead route, courses +30 % longer, HUD and start screen rebuilt, sky select fits 720.
- **R16**: no dead clicks (fallback ring + ghost reticle), the chain system resurrected, scale
  +28 %, reticle sized to the ring, cape rebuilt, HUD aim corridor, one bottom pill.
- **R17**: THE LIGHT AND THE IMAGE — the light rig restored, the palette turned to stone, the
  grade un-crushed, the courier rebuilt (12 parts + a riding light), the cloud deck cooled, the
  start screen turned into a key-art layout, the permanent cream circle bug fixed.

## R18 — THE TEMPEST PACK (new content round)
### The 10 worst things I saw (start, select with 15 skies, sky 1 run, sky 16, 17, 18, endless, lose, win)
1. **THE CONTENT WAS FOUR ROUNDS OLD.** Since R14 nothing new has arrived: skies 13-15 are the
   same trap count with a different adjective, and the R13/R14 mechanics (wells, runways) were
   never even seen in a screenshot. The brief asked for real content and the game had none.
2. **EVERY HAZARD IN THE GAME IS A PLACE.** Mines, wisps, wells, lances-to-come: you can see them
   and steer around them. Nothing in 17 rounds tested **when** — there was no timing puzzle.
3. **THERE WAS NEVER A REASON TO LEAVE THE RACING LINE.** The route is ring to ring and the orbs
   hang on it; the best line is the shortest one, so risk had no payout.
4. **THE HUD HAD NO SLOT FOR A SECOND OBJECTIVE.** Orbs, gates and wells share one chip; anything
   new would have had nowhere to be counted.
5. **18 CARDS HAD TO FIT A 720 px SCREEN** next to the endless card and the suit row.
6. **THE THREE NEW SKIES NEEDED THEIR OWN RULES**, not just "sky 15 with more mines" — the mutator
   system was the only thing making late skies feel different and it had run dry.
7. **ENDLESS IGNORES EVERYTHING NEW.** It builds its own course from `genAhead`, so any new
   obstacle would have been invisible in the mode people replay most.
8. **THE WIN PANEL'S THIRD CHALLENGE WAS HARD-CODED** to gates / wells / "perfect chain x5", so
   new content would have arrived with no goal attached to it.
9. **FIRST DRAFT OF THE LANCE WAS A WHITE WALL.** A 28 m additive column at alpha 2.4 + bloom put
   a blown-out white slab over the middle of the frame — exactly the R15 gate mistake, repeated.
10. **FIRST DRAFT OF THE LANCE WAS ALSO INVISIBLE.** A 2 m near-black pebble against a bright sky
    at 60 m, with no hint of where the column was about to fire — a timing hazard you cannot see
    before it fires is a spike, not a puzzle. (Bonus: 12 m-off-line shards were a coin flip, and
    the lose panel did not mention the new objectives at all.)

### R18 — what I changed (all of the above)
- **NEW HAZARD — THE ARC LANCE.** An obsidian pylon on a cycle: DARK -> CHARGE (0.8 s, core
  flares, ring tightens, rising tone) -> LIVE (a 28 m lightning column, -4 s and a violent
  knockback). **Counterplay: a PERFECT release within 17 m of a DARK lance GROUNDS it for the
  rest of the sky** (+450, and +1200 for every lance on the course) — the same "get close on
  purpose and it pays" contract as the mines and the wells, applied to a *timing* puzzle.
  It is drawn as a **ghost column at all times** (the corridor it will fire down), 45 % bigger,
  and the live column is a hollow rim-lit tube instead of a solid slab.
- **NEW PICKUP — THE CHRONO SHARD.** Gold time crystals parked 9-14 m OFF the racing line:
  **+6 seconds** each, +600, +1500 for the set. They announce themselves 50 m out and magnet in
  inside 13 m so the detour costs a swing, not luck. The first thing in the game that pays in
  clock instead of score.
- **3 NEW SKIES (16-18)** with their own palettes: TEMPEST SPIRE (blue storm front, 5 lances),
  SHARD FALL (hot gold dust, 5 shards), THE ECLIPSE (7 lances + 4 shards, everything at once).
  The select screen fits all 18 at 720 with the mod chips.
- **3 NEW RULE MUTATORS (10 of 18 skies now bend a rule)**: STORM FRONT (lances barely rest +
  headwind), FEVER SKY (score x3, clock burns 1.4x), THE ECLIPSE (x1.5 score AND a real change to
  the light rig — hemi 0.32x, sun 0.20x, exposure 0.82, fog pulled to 390 — so the sky you fly is
  actually dark and the emissives are the only light).
- **ENDLESS INTEGRATION**: lances from ~1.1 k and shards from ~0.8 k of difficulty, recycled with
  the rest of the course; a shard is +6 s there too, and the HUD shows a running shard count.
- **NEW HUD CHIP** (`◆ shards  ⚡ lances grounded`) that lights up when the set is complete, plus
  shard/lance lines on both the win and the lose panel, and the win panel's third challenge now
  follows the sky's own new idea (all shards -> all lances grounded -> gates -> wells -> chain).
- **NEW SOUNDS** for both: a charge ramp, a strike crack, a grounding thud, a three-note chime.
- `#win` test hash added (jumps to the win panel on sky 16 with the new challenges met).

## Verified with shot.mjs (zero console errors in every run)
Start screen (18 skies badge) · sky select with 18 cards · sky 16 autopilot (lances + ghost
columns + shard shafts in frame) · sky 17 (FEVER chip, 5 shards) · sky 18 (ECLIPSE relighting,
7 lances) · endless SKY RUN with the new chip · lose panel · win panel with "GROUND ALL 5 LANCES".

## Still weak (honest — R19 starts here)
- **THE LANCE HAS NEVER BEEN SHOT LIVE IN A SCREENSHOT.** The ghost column and the pylon read, but
  no captured frame shows a firing column or a strike. Verify the live column, the hit and the
  grounding burst actually look right at play distance — they are tuned by arithmetic, not by eye.
- **THE SHARDS HAVE NEVER BEEN COLLECTED.** The magnet should make them fair, but nobody has flown
  a line that takes one; +6 s may still be too weak to justify a 12 m detour.
- **THE ECLIPSE IS DARKER, NOT DARK.** The cloud deck still lifts the whole lower frame to violet,
  so "the sun is dead" is a lighting change more than an image change. It wants a dark deck.
- **THE HUD IS STILL FIVE GREY SLABS** and the giant centre-screen "PERFECT x43 +2160" still sits
  on top of the timer and the milestone line.
- **THE ROCK IS STILL FLAT** (no texture, no crevice AO) and the **mantle still breaks up at
  speed** — both carried over from R17, both still the biggest art gaps.
- **NO TOUCH CONTROLS**, and the test bot still never touches a well, a runway or an ice isle, so
  R13/R14 content remains unproven as well as R18's.
- **THE CLOCK STILL NEVER BITES FOR A GOOD PLAYER**: the bot crosses sky 1 with 80 s left and the
  chain multiplier reaches x80, so the "one more try" pressure is still missing.
- **THE FALL PENALTY IS STILL SILENT** on the clock chip itself.
