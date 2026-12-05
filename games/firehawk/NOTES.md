## Round 25 (this round) — focus: FULL PLAYTHROUGH POLISH — the empty plain, the magenta wash, the HUD

---

## Older rounds, summarised (git history has the detail)
- **R1-R12** built the loop (fly, soak blazes, save three buildings) and the economy
  (water tank, street tender, combo, overdrive, the G bucket drop).
- **R13-R17** fought the camera and the fire lighting: the chase cam is now 33 m back with an
  aim point that leads the velocity and leans to the objective, and the fire light went from
  a 62 m orange floodlight to a physical 26 m source.
- **R18-R19** added the igniter DRONE and the HAZMAT chem plant.
- **R20-R22** were an art-direction campaign: the "tan city" turned out to be the split-tone
  grade plus CLOSED additive fire shells (R22 opened them); fog went 190 -> 52 m; contact
  shadows and a heli skin were added.
- **R23** added the BURNING AIRSHIP (missions 21-22, endless escalation from wave 6) and
  fixed the mission-select layout and the marker clamping.
- **R24** rebuilt the airship as a machine (ribbed envelope, red fins, FH-07 stencil, 11
  additive flame tongues instead of an emissive sphere), added the `#bigAlert` hazard banner
  for the airship arrival and every endless wave, rebuilt the water jet as a fanning droplet
  cone with a low-pressure skirt, added a 10-step camera-occlusion march down the boom, and
  gave the score panel live combo text.

### The 10 worst problems I could see in my own screenshots at the start of the round
1. **THE CITY WAS A HANDFUL OF BOXES ON A BARE FIELD.** The single loudest problem in the
   game. Two bugs in the suburb ring: the grid was built around `ox/oz` (the PLAY AREA
   origin) instead of 0,0, so the whole ring was offset up to 150 m to one side; and
   `keepOut` was half the city *diagonal* + 3.4 cells, which punched a ~320 m hole through
   the ring. Everything between the last play tower and 159 m out was bare black tarmac.
2. **The magenta wash** (R24's #1 leftover, seventh round running): saturated `bot` +
   purple-grey fog + a warm split-tone = one red field on every warm mission.
3. **The fires read as campfires** — short flame card, faint plume, nothing on the skyline.
4. **The sky's upper half was a saturated pink-magenta slab** (the horizon colour bled two
   thirds up the frame and the cirrus was tinted with it).
5. **The FLIGHT BRIEF panel wrapped "G bucket" onto an orphan line** — a layout bug sitting
   over the tac map in the first 5 s of every mission.
6. **The combo meter was an empty 4 px bar** — an unreadable, "broken widget" look for the
   first 20 s of every mission.
7. After fixing 1+2 the city went **cold and under-exposed** (my own regression — caught it
   in the shot, fixed in the same round).
8. The suburbs were **warm tan** (0x767066) — 200 of them would have been a beige wall.
9. Mission 19+ had **never been shot** with the new ring; density and fps were unverified.
10. Win/lose/restart had **not been verified end to end** this round.

### What I changed
- **THE SUBURB RING WAS REBUILT** (`buildCity`). Centred on 0,0; keep-out is now
  half the play footprint + 0.62 cells, so the ring starts immediately outside the last
  kerb; 9 cells out instead of 7; instance cap 260 -> 460; heights now grow with distance
  (`7+rnd*15 + min(30, dist-cityHalf)*0.13`) so the play city keeps its silhouette while
  the frame fills to the horizon; albedo 0x767066 -> 0x5d6068 (cool concrete).
  **This is the change of the round.** Mission 1 and mission 19 now read as a city.
- **THE MAGENTA WASH IS GONE.** Every warm `bot` desaturated towards amber/brick
  (`dusk` 0xb8333c -> 0x9e4a3a, `firestorm` 0xf04d12 -> 0xd0632c, `sunset` 0xf0762f ->
  0xdd7c3e ...) and every warm `fog` moved from purple-grey to COOL SLATE, so aerial
  perspective separates the skyline without tinting it pink. Grade: `sat` 1.14 -> 1.05,
  `warm` 0.60 -> 0.34.
- **SKY TURNOVER.** The horizon gradient now turns over at pow 1.35 instead of 0.72 and the
  cirrus takes a desaturated blend instead of `bot*1.10` — the upper sky is cool again and
  the warm stays on the horizon where a sunset belongs.
- **FIRE SCALE.** Flame card height 9.2+heat*11.4 -> 10.4+heat*13.0, plume 2.3/2.9 ->
  2.6/3.5 of the flame and its alpha floor raised — a blaze now throws a real column.
- **LIGHT/EXPOSURE** (fixing my own regression): key 0.66 -> 0.52 towards white at
  si*2.62, exposure 1.20 -> 1.40. The city is lit again without going back to orange.
- **HUD.** The flight brief is now a header + a nowrap keycap strip + one tip row (no more
  orphan line); the combo bar has 8 tick marks so it is legible before the first chain.

### Verified this round (screenshots, not guesses)
Title -> mission select -> mission 1 flown with real keys -> spray (F held across the
shot) -> win panel (CITY SAVED, 3 stars, A, best score) -> RETRY back into play ->
timeout loss panel (MISSION FAILED) -> RETRY -> mission 19 Meltdown (rain, chem, drones,
smoke, embers): dense burning night city, **59.5-60.0 fps**, **zero console errors on
every run**.

### Still weak (start the next round here)
- **The play area and the suburbs now look the SAME.** Fixing the empty plain removed the
  only cue for "where my mission is". It needs a value or haze break — e.g. the outer two
  rings pushed further into the fog, or a dim perimeter of unlit blocks — so the eye can
  find the play zone in one glance.
- **The city is still monochrome blue-grey.** It is no longer magenta, but there is very
  little warm light ON the buildings; the sunset lights the sky and not the city. The
  sunlit faces need a warmer key without going back to R22's orange wash.
- **The score panel is still a lonely box dead centre of the frame** over the action. The
  ticks helped but the real answer is to move the score into the top-left objective panel
  and let the centre of the screen be the game.
- **The bottom water slab is still the ugliest HUD element**: a 340 px segmented blue bar
  with three cramped micro-rows under it.
- **Camera occlusion still loses the helicopter** behind a tower in a street canyon
  (needs an orbit-around fallback, not a shorter boom).
- **The win panel is an opaque text table** that hides the city you just saved; no
  after-action camera move.
- **Missions 2-18 and 20-22 have still never been flown end to end**; the airship missions
  are tuned on paper only.
- **No music**, and no melodic identity.

