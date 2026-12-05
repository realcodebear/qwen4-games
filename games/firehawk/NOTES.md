## Round 24 (this round) — focus: FUN & DEPTH — events, the airship's read, the water verb, camera occlusion

### Older rounds in one paragraph (git history has the detail)
R1-R12 built the loop (fly, soak blazes, save three towers) and the economy (tank, tender,
combo, overdrive, bucket drop). R13-R17 fought the camera and the fire lighting: the chase cam
is now 33 m back with an aim point that leads the velocity and leans to the objective, and the
fire light pool went from a 62 m orange floodlight to a physical 26 m source. R18-R19 added the
igniter DRONE and the HAZMAT chem plant. R20-R22 were an art-direction campaign: the "tan city"
turned out to be the split-tone grade plus CLOSED additive fire shells (R22 opened them), fog
went 190->52 m, contact shadows and a heli skin were added. R23 added the sky content — the
BURNING AIRSHIP (two new missions, endless escalation from wave 6) — and fixed the mission-select
layout and the marker clamping.

### The 10 worst problems I could see in my own shot.mjs screenshots this round
1. **THE AIRSHIP WAS AN ORANGE BLOB.** The R23 envelope was a pale-grey ellipsoid with a big
   emissive SPHERE on the aft third. Under the bloom that sphere ate the whole silhouette: in
   frame the airship was a lava-lamp lump with no hull, no fins and no direction of travel.
   The one piece of content R23 shipped was the worst-presented thing in the game.
2. **The airship had no arrival beat.** It appeared with a line of 24 px text and a world
   popup. The biggest event in the game (a 21 m zeppelin entering over the skyline) was the
   quietest moment on screen.
3. **THE WATER JET WAS STILL A SOLID WHITE PILLAR** (ninth round running). The sheet's 0.46
   alpha clamp stacked with the additive core, seven fat 0.6-1.0 m additive blobs a frame and
   the mist fan into one saturated white column hanging off the belly. It read as a rocket
   plume, not water, and it hid the tower you were aiming at.
4. **Every droplet spawned inside a 0.34 m circle with under 2 m/s of lateral speed**, so the
   stream fell as one unbroken column with no fanning, no skirt and no sense of pressure.
5. **THE SCORE PANEL WAS STILL AN EMPTY BOX** (eighth round). "COMBO" with nothing beside it
   and an empty fuse bar — the panel had no readable content for the first 20 s of every
   mission, dead centre of the frame.
6. **The camera went through towers.** The occlusion test only lifted the camera point when it
   landed INSIDE a roof box, so any time a tower stood between you and the 33 m chase
   position the frame filled with flat facade and the helicopter vanished from the shot.
7. **Nothing in a mission ever felt like an event.** Wave starts, airship arrivals, chem
   plants and the last-building alarm all used the same small `#alert` line, so the escalation
   curve existed in the numbers and nowhere on screen.
8. **The airship's flame was particles only.** A fire with no geometry at 30-60 m is a few
   grey puffs; you could not tell how bad the ship was until the soak bar told you.
9. **Missions 2-20 have still never been flown end to end**, and the two airship missions are
   tuned on paper only.
10. **The `dusk`/`firestorm` grade still floods the frame magenta.** Smoke banks plus a
   saturated horizon `bot` plus the warm split-tone turn every warm mission into one red wash
   (untouched since R22 — my R24 shots confirm it, I just ran out of time to fix it safely).

### What I changed
- **AIRSHIP REBUILT AS A MACHINE** (`ENVTEX`, `buildAirshipProto`, `updateAirships`).
  - New envelope skin: dark charcoal-olive doped fabric with a cool top-lit sheen, hard rib
    seams, a brighter red livery band, soot wash aft and a stencilled **FH-07** registry number
    on the flank. Material colour dropped 0xcfcabd -> 0xc2beb2 over a much darker albedo.
  - **The emissive blister sphere is gone.** It is now a scorched hull panel plus **11 additive
    flame tongues** (`TONGUE_TEX`, a vertical heat gradient: white-hot root -> orange -> red
    smoke tip) ringing the aft third. They stretch, flicker at two frequencies, lean with the
    wind and shrink as you soak the envelope — so the ship's condition is readable from the
    silhouette, not just the soak bar.
  - The additive glow shrank from a 9-15 m halo to a 5.5-9 m one at less than half the opacity.
- **NEW MAJOR-THREAT BEAT: `#bigAlert` + `bigAlert(title, sub, secs)`.** A full-width hazard
  strip with a slam-in scale animation that sits above the frame. Wired to the **airship
  arrival** (with a screen flash and a camera shake) and to **every endless wave**, each with a
  sub-line that says what is new in that wave. This is the escalation cue the game never had.
- **WATER JET REBUILT** (ninth attempt, but this time by removing rather than tuning):
  sheet alpha clamp 0.46 -> 0.26, core 0.13 -> 0.07, the seven fat blobs cut to two smaller
  bluer ones, and the main droplet stream re-specced as a **fanning cone** — 34 drops at
  1.4-5.0 m/s lateral out of a 0.42 m nozzle, plus a new **5-drop low-pressure skirt** thrown
  out wide and slow where the stream loses pressure. The jet now reads as water travelling
  through the air with a visible wet pool under it, and it no longer hides the tower.
- **CAMERA OCCLUSION** — a 10-step march down the camera boom. If the sight line to the
  aircraft is blocked by an unburned tower the boom pulls in to the nearest clear step (and
  lifts clear of whatever it stopped on, eased). You can no longer lose your own helicopter
  behind a facade.
- **SCORE PANEL HAS CONTENT** — the combo row always states the live multiplier (`x1` idle,
  `x3 12s` when chaining) and tints brighter as the chain grows, so the panel is never blank.

### Verified this round (screenshots, not guesses)
Title -> mission select -> mission 1 flown with real key input (W/D/mouse) -> spray: the jet is
now a fanning droplet stream, not a pillar. Mission 21: `BURNING AIRSHIP` hazard banner slams
in, the envelope reads as a dark ribbed zeppelin with red fins, the FH-07 stencil and orange
flame tongues on the aft third, soak 100% -> 82% while spraying. Mission 2 flown and soaked.
Win panel still lands (CITY SAVED, 3 stars, A rank, best score). **Zero console errors on
every run.**

### Still weak (start the next round here)
- **THE MAGENTA WASH (problem 10) is still there and it is the biggest art problem left.** The
  `dusk`/`firestorm` horizons (`bot:0xb8333c` / `0xf04d12`), the warm-tinted smoke banks and
  the warm split-tone stack into a single red field on every warm mission. It needs the horizon
  desaturated, the smoke banks pulled cool, and the warm highlight ramp tightened — but it is a
  change that touches every frame, so it needs its own round with shots after every edit.
- **Camera occlusion is only half-solved.** Pulling the boom in fixes the common case; when a
  tower is genuinely between you and a street-level fire (a wreck fire in a canyon) the
  helicopter still disappears. It needs an orbit-around fallback, not a shorter boom.
- **The fires still read as campfires from cruise altitude.** The plume exists but is short and
  there is no facade burn, so from 60 m up "the city is burning" is still mostly HUD text.
- **No replay hook beyond stars.** No best-time comparison shown in-run, no per-mission rank
  on the card, no daily/run challenge, and nothing teases the next unlock while you play.
- **The win panel is a text table.** It hides the city it just saved behind an opaque card;
  there is no after-action camera move over the burns you put out.
- **Missions 2-20 have still never been flown end to end by a human or a bot.**
- **No music.** There is a good SFX/bed stack (rotor chop, wind, fire, tension drone) but no
  melodic layer, so the game has no identity hum.
