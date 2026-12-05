# Lakefish — notes (marathon, round 18)

## Pitch
Angler on a dock at golden hour. Hold to charge a cast at a marked target, watch the shadow
approach, click the instant it STRIKES, then win a tension duel: hold to reel, ease off on
surges and RUNS, tap out weed snags and ANCHORED fish, shoo the heron, chum your own line,
steer the lure, survive a motorboat wake and lightning. Land it -> it thrashes in the net while
the weigh-in card pays out. **25 trips, 18 species, 5 lures, endless session.**

## Rounds 1-17 (compressed)
- **R1-4 feel:** rod + reel + bend, per-state camera, line durability, guaranteed biter,
  slow-mo catch; procedural sky/water/bloom, instanced trees, per-species models; trips incl.
  ENDLESS, the HERON, WEED snags, trophy shelf; hookset graded PERFECT/GOOD/LATE, combo, THE RUN.
- **R5-8:** the duel became a real duel, hard camera cut per state, click-while-waiting is a
  TWITCH, a SHADOW meter, 3 lines per trip; water shader + golden-hour sun + cabin/campfire;
  fight heading from camera; lure choices, HUD console.
- **R9-12:** fight camera work, surge telegraph, heron framing, music; cast target made real,
  STRIKE camera, popup stacking, level select; bugs (fish out of the lens, hookset ring);
  **art direction:** water rewritten, palettes repainted, fish with painted skin maps, hairline line.
- **R13 content:** Mirror Carp DIVES, Mud Lurker AMBUSHES, Glass Darter, CHUM (E), RISING WATER,
  `set` goal type, trips 18-21.
- **R14-16:** BONUS objective on every trip, readability, angler rebuilt as a person, fixed fight
  camera, tension gauge rewritten, hooked fish made visible, aim guide, popups capped.
- **R17 art:** foam belt bug fixed, whitecaps laced, water depth ramp, sky glow band + cloud
  undersides, forest depth, fish made dielectric, HUD one instrument plate, zone gauges, S-curve
  grade, tight bloom, ROD_BACK cut.

## Round 18 (this round) — NEW CONTENT: the lake got new hazards, verbs and trips
### The 10 worst problems I could see (title, select, ready, charge, wait, strike, 4x fight,
### dive, weigh-in, win panel, trip 22/23/24/25, bot runs)
1. **The wait is still the weakest 8 seconds in the game** — one button, a 6 px bobber, no input.
2. **The near deck is a black wedge.** Every play frame has a third of it as flat dark brown with
   a black ellipse (the landing net rim) that reads as a HOLE punched in the planks.
3. **The duel camera never moves.** A fixed anchor 8 m back with a 53° lens made the fish a 40 px
   smudge while the pier filled a third of the frame. No drama in the main mechanic.
4. **The props that do exist are behind the camera.** The barrel/crate/bucket sit at z 50-55 and
   the ready camera stands at z 52.2, so all the dressing is off-screen and the visible strip is bare.
5. **Nothing new has happened on this lake since round 13** — trips 22+ would be the same species
   pool and the same fight script forever.
6. **Every fish runs one script.** surge/run/dive/lurk are all the player has to learn.
7. **The level-select footer stacked up** — `showSelect()` INSERTED a new "21 TRIPS · SCROLL" rail
   on every ESC, so it printed twice, three times…
8. **The title panel lies**: "21 trips · 15 species" (it was 21/17) and lists none of the verbs.
9. **New hazards had no label** on the trip cards, so anything added is invisible to the player.
10. **The boat/thief/hint plumbing was easy to stomp**: hints are overwritten by the wait copy and
    the thief warning never reached the screen; the motorboat moved along Z and left the lake in 2 s.

### What I changed (content first)
- **THE MOTORBOAT (new hazard, trips 22 + 25).** A modelled runabout (hull, cabin, rail, motor,
  nav light with its own point light) crosses the far half of the lake laterally with a pooled
  white wake, bow spray and ripples. It SCATTERS every fish within 9 m; if its wake passes over
  your bobber it drags the lure 3.4 m, kills the candidate and (in a fight) costs 9 % line.
- **LIGHTNING (new hazard, trips 23 + 25).** A jagged bolt line + point-light flash + thunder,
  aimed at the bobber half the time. It scatters everything within 22 m and, if it lands close,
  costs 16 % line mid-fight or wipes the candidate while you wait.
- **THE BAIT THIEF (new wait event, trips 23-25).** A dark raider with glowing eyes swims in to
  your lure and NIBBLES for 3 s: TAP to yank it off (+40, spray, ripple) or it STEALS the bait and
  the cast is gone. The wait now has a second, failing verb.
- **STEERING (new mechanic, every trip).** A / D (or arrow keys) walks the lure along the surface
  against a slow current; landing it on a rising ring pays +25 and makes bites fast. Dead time is
  now something you do.
- **THE ANCHOR (new fight verb).** Stone Bullhead / Shovelnose wedge on the lake bed: the reel does
  NOTHING and frays the line, only TAPS startle it off (its own gauge). For the first time the
  answer to "hold" is "no — tap".
- **3 new species** (Chrome Sauger, Stone Bullhead, Silver Shovelnose) and a **new goal type:
  `weight`** — the day's total on the scales in kg, tracked in `G.kg` and paid in finishCatch.
- **4 new trips (22-25):** The Trawler Wake (boat, 5 fish), Thunderhead (lightning + thief, 4600 pts),
  Bottom Feeders (9.0 kg WEIGHT goal, anchored fish), The Long Night (all three new species, every
  hazard on the lake). Trip cards now tag MOTORBOAT / LIGHTNING / BAIT THIEF.
- **Foreground rebuilt.** The net rim is rubber-and-tape instead of black, the rope coil is small and
  on the rail, and the strip the lens actually sees (z 46-51.5) now holds a tackle tray with six
  lures, a cooler, a creel, a deck lantern and two warm fill lights — the planks read as timber.
- **Duel camera dolls in.** The anchor walks toward the fish as the line comes in (fov 46 -> 37,
  look target 60/40 fish/pier) so the fish fills the frame and the angler stays at the edge.
- **Bugs:** the duplicate scroll rail is now one reused node; the title says 25 trips / 18 species
  and lists A/D, the thief, lightning and the wake; the motorboat heading bug (it sailed off in 2 s);
  the thief warning; the bot now scares thieves and taps anchored fish.

### Still weak (start next round here)
- **The boat is a modelled box-boat at 20-30 m** — it reads as a red lump, not a motorboat. It needs
  a real silhouette from behind/side, a proper V wake decal on the water and an engine note.
- **The lightning bolt itself is a 1 px THREE.Line** — it is basically invisible; the flash and the
  splash carry it. Give it quads/a shader ribbon and a cloud-to-water glow.
- **The thief is 20 px.** It needs to be 2-3x bigger, surface-adjacent, with a "TAP!" prompt pinned
  to it in world space (the hint line alone is easy to miss).
- **Steering has no feedback on screen**: no arrow/chevron under the bobber, no current direction
  read, and the rise ring it lands on is a hard white donut.
- **The anchor verb is only reachable on trips 24-25** and its gauge reuses the weed-shake bar, so
  the two look identical.
- **The near water is still flat/milky** in the lower right and the storm palette is very dark and
  muddy in the middle distance (trip 22/23 read almost black).
- **The trees are still cones**; the angler is still a stack of boxes seen from behind.
- **Star thresholds for trips 22-25 have never been traced** with a real playthrough, and the
  +400 bonus shifts them. The WEIGHT goal in particular is untested end to end.
- **No records/stats screen**; the win panel can still stack over the title if a trip ends from a
  menu state.
