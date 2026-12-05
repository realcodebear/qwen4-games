## Round 21 (this round) — focus: BUGS, CONTROLS, CAMERA, GAME FEEL

### The 10 worst problems, all seen in my own shot.mjs screenshots
1. **The aim reticle was invisible**, so the core verb had no feedback. It sat at 0.16 additive
   opacity — nothing on a sunlit roof — and the soak window was 5.2 m of a 17 m block. You could
   hold F for three seconds and never learn the water was not landing on anything.
2. **Marker tags were painted ON TOP of the fires.** Every marker was anchored 3.5 m above the
   objective; a blaze flame is 7-13 m tall, so "1 · 17m" / "SPRAY IT" sat inside the flame you
   were trying to look at.
3. **The camera was 25.5 m back for a 9 m airframe at a 56-degree lens** — the helicopter spanned
   a third of a 1280 px frame and the tail boom hung off the left edge in the very first shot.
4. **The mission-open camera swoop fought the chase cam.** It started 46 m back / 26 m up while
   the NDC reframe clamps the chase distance to 34 m, so second 1 of every mission was a lurch.
5. **Overdrive was a blinding WHITE PILLAR** from the belly to the street (1.55 m sheet + the
   full 22-drop additive curtain). It was brighter than the fire it was fighting.
6. **OVERDRIVE was announced TWICE at the same instant** — the big `#odBanner` and a world-space
   `OVERDRIVE!` popup stacked over each other on the skyline.
7. **The water jet was the opposite problem at normal power**: after R20 it was a few grey pixels
   over a bright roof. Near-white on an orange fire has almost no contrast.
8. **The city was a tray of beige crackers.** The lot plates (3 of 6 tones bright sand) and the
   pavement tile (#8a8172) plus two pale roof tones made huge tan planes the dominant surface
   in almost every frame.
9. **Every blaze had a hard-edged orange saucer painted under it.** The flat ground-glow plane
   foreshortens at a 25-degree camera, so its radial fade reads as a hard ellipse.
10. **The airframe was a shiny red plastic toy** — roughness .32 / metalness .2 on a big smooth
    sphere plus a mirror-glass nose threw blown-out white highlights over the whole cabin.

### What I changed
- **Aim feedback rebuilt**: soak window 5.2 m -> 8.0 m; the reticle is now a real target — dim
  blue 6.6 m ring out of range, bright mint 8.6 m pulsing ring the instant you line up (opacity
  0.34 / 0.85). You can see from any screenshot whether the water will land.
- **Markers anchored above the flame** (15 m lift for fires, 5 m for people/tender, 3 m for
  drones). No label ever covers a blaze again.
- **Chase cam 25.5 m -> 33 m** (and the mission-open camera now starts at 30 m / +13, i.e. where
  the chase cam settles) so the whole helicopter, its rotor disc and the roof under it are in one
  readable shot from frame 1.
- **Overdrive column tamed and re-tinted**: width 1.55 -> 1.18, droplets 22 -> 14 a frame, and
  the foam/rim colour pulled from near-white to CYAN so the stream stays a cool shape on top of
  a hot orange fire.
- **The duplicate OVERDRIVE popup deleted**; the top banner is the only announcement.
- **Jet restored to a readable cascade**: sheet alpha 0.40 -> 0.70 (shader clamp 0.30 -> 0.46),
  core 0.07 -> 0.13, mist fan 0.30 -> 0.46, body mixed towards cyan instead of white.
- **City value structure fixed**: lot tones 0xd9d2c2/0xcbb489/0xb08264 -> the dark end of the
  range, pavement #8a8172 -> #6b6862, kerb band 0x8e8779 -> 0x6d6a63, roof tones all four now
  mid-to-dark membranes. The pale facades now pop against a dark floor instead of vanishing into
  a beige field.
- **Fire ground glow**: 12 m @ 0.44 saturated orange -> 7 m @ 0.30 at 80% sat / 0.28 light. The
  painted saucer is gone.
- **Airframe materials**: satin paint (roughness .62-.68, metalness .04), darker cream, matte
  glass, rougher metal. No more white blobs on the cabin.
- **FLIGHT BRIEF** is two lines instead of five and fades after 5 s instead of 7.

### Verified this round (screenshots, not guesses)
Title -> select -> mission 1 (framing good at 0.7 s) -> warp onto a blaze -> soak bar 41% with a
visible mint target ring -> OVERDRIVE banner + controlled blue column -> CITY SAVED panel ->
NEXT MISSION loads mission 2 and flies clean. Mission 17 (night, drones) loads clean with a full
smoke column on every blaze. **Zero console errors on every run.**

### Still weak (start the next round here)
- **The water jet is still not satisfying.** It reads now, but it is a straight vertical column —
  no ballistic arc, no impact burst on the roof, no steam wall where it hits the fire. This is
  still the single biggest gap in game feel; the core verb should be the best thing on screen.
- **The helicopter has no landing gear contact, no downwash and no ground effect.** It floats
  over the city like a sprite. A rotor downwash dust ring on the roof under it would fix half of
  that.
- **The city is still a maquette at altitude** — one shared window grid stretched over every
  facade, and blocks are flat plates with a lip. Rooftop clutter exists but is sparse.
- **Missions 2-20 have still never been flown by a human**; only hooks and the autopilot clear
  maps. The objective panel on 17 is back to six chips + a "+2" overflow.
- **No music, no heat shimmer, liveries are colour swaps**, and the lose screen hides the city.
- **The chem plant is still a 2.7 m prop** — fifth round in a row.
- **The drone is still the weakest enemy read**; the promised off-screen edge arrow was never
  built.
