# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + numbered HUD marker) -> fly it -> hover and SOP it
-> manage the tank and your bucket charges -> chain blazes for a combo -> beat the bonuses.

## Structure
**15 missions + ENDLESS (Night Siege)** + a WATCH AUTOPILOT demo. Level-select cards with
stars, best score, S/A/B/C rank, mechanic chips, 3 stars + localStorage, `#all` unlocks.
**4 unlockable HELI LIVERIES** bought with campaign stars (12 / 27 / 40).
ESC pause, R restart, M mute, **G bucket drop** (or right mouse), F spray, SPACE/SHIFT up/down.

## Rounds 1-14 (summary)
**R1** flight model, chase cam, fires, water jet, HUD. **R2** dusk art direction, real textures,
instanced traffic. **R3** minimap, burning cars, winch rescues, gas cylinders, fire spread.
**R4** jet rebuilt, results screen, bonus objectives, FIRE SURGES. **R5** balance + water
economy, autopilot harness. **R6-R7** blaze billboards, lighting/fog pass, PLUME card.
**R8** building COLLAPSE, WATER TENDER, EMBER STORMS, mission cards. **R9-R10** polish, balance
rebuilt (the game had been UNWINNABLE), colour grade, results card. **R11** jet as droplets,
fires resized, soak bar / minimap contrast fixed. **R2** street skirt, real facades, ambient
cut, lit smoke, sun dropped for raking shadows. **R13** HELI-TACK BUCKET DROP, SMOKE BANKS,
missions 14-15, CLEAN SWEEP bonus, camera pulled back. **R14** sun-core bloom fix, night
ground, rescue beacon, smoke columns, HUD decluttered, 4 LIVERIES, route numbers, difficulty.

## Round 15 (this round) — focus: FULL PLAYTHROUGH POLISH

### The 10 worst problems, as seen on screen
1. **Every warm mission was pale pink-lavender MUD.** Sunset / Evening / Golden / Smoke Hell
   all rendered as one flat desaturated wash: `sun.intensity = si*2.15` (5.4!) + hemi 1.5 +
   fill 0.9 + a 1.24 exposure meant NO surface ever went dark, so the fire, the markers and
   the heli had nothing to read against. This was the single biggest problem in the game.
2. **The water jet — the core verb — was a 3 px white thread.** The sheet was 0.55 m wide,
   alpha clamped to 0.34 with a 0.18 grain floor (effective 0.06), so spraying looked like
   shooting a laser. You could not tell whether you were hitting the fire.
3. **The bucket drop was a flat cyan ELLIPSE lying over the city.** Two 26 m / 40 m additive
   rings at 0.9 opacity — the game's most expensive ability looked like a rendering bug, and
   R14's "water load" droplets were invisible inside it.
4. **Rain did not exist.** RAIN is a rule in five of the sixteen missions ("halves your
   refill") and it was 700 point sprites at size 0.2 / opacity 0.42 — a few specks per
   frame. The player had no way to know the mechanic was active.
5. **The mission rules were not on screen during the mission.** The select cards advertise
   RAIN / SMOKE BANK / GAS CYL / EMBER STORM, but the in-mission objective strip only showed
   bonus objectives, so half the campaign's rules were invisible once you flew.
6. **Smoke was pale fog, not soot.** The plume card topped out at 0.30 grey and the particle
   puffs at 0.30, so every blaze threw a light grey CAULIFLOWER that sat on top of the fire
   you were fighting and bleached the skyline. On the title screen it was a white smudge.
7. **Locked mission cards were unreadable.** `opacity:.5` over a dark backdrop made the
   mission NAME and the mechanic chips illegible — you could not see what you were working
   towards, which kills the whole "one more try" loop.
8. **The sky was a flat slab.** The horizon colour bled two thirds of the way up the frame
   and the cloud band was a 0.3-wide slice, so dusk frames had an empty gradient and no
   clouds; the sun band also blew out the top of the frame.
9. **The searchlight was still a flat grey wedge** stapled under the heli in every night
   mission (R14's gradient fix was not enough — a constant cone shows full width from
   every angle, and it desaturated to grey against a dark sky).
10. **Rooftop water tanks were near-black cylinders** in every shadowed roof — at a glance
    they read as a hole punched in the building, right where you usually hover.

### What I changed
- **THE WASH FIX (lighting + grade).** Key light `si*2.55`, hemi `hi*0.98+night*0.72`, fill
  `0.60+night*0.42`, exposure `1.10+night*0.30`. The grade gamma went from a midtone LIFT
  (0.98) to a real S-curve (1.03-1.07), lift down, sat 1.16->1.20, vignette 0.36->0.42.
  Sunlit faces are hot, shaded faces fall into real shadow, and the fire is the brightest
  thing on screen again. Verified on missions 1, 2, 3, 6, 13, 14 and ENDLESS.
- **PALETTE.** Every fog colour re-tuned deeper and cooler (sunset 0x9c7c86 -> 0x5e4a60,
  dusk 0x74546a -> 0x453048, firestorm 0x8a5450 -> 0x563026 …), horizon `bot` values
  desaturated so the sun band stops clipping.
- **SKY.** Gradient exponent 1.15 -> 0.72 (the horizon stops eating the frame), zenith
  cool-down deeper, and the cloud deck is now two octaves covering the whole lower sky with
  lit tops and under-lit bases.
- **WATER JET** rebuilt for visibility: sheet 0.34/0.55 m -> **0.34/1.15 m**, grain floor
  0.18 -> 0.42, alpha clamp 0.34 -> 0.46, core 0.08/0.26 -> 0.16/0.52, mist fan 0.085 ->
  0.20, then the per-frame alphas backed off (0.92/0.34 -> 0.80/0.22) so the lower half does
  not become an opaque white waterfall at night. It now reads as a real cascade from across
  the map AND up close.
- **BUCKET DROP** rebuilt. The two huge rings are gone (one 13 m, 0.42 s). The read is now a
  190-drop curtain from the hatch to the roof, a 90-drop rebounding spray collar on the
  surface, and 80 steam puffs boiling up.
- **RAIN** rewritten as **LineSegments** — 1300 real vertical streaks, one draw call, falling
  at 60 m/s and blown by the crosswind, plus a cold blue-grey screen veil. Point sprites can
  only ever be round dots (it read as snow); lines cannot.
- **SMOKE** is soot now: plume card 0.30 -> 0.145 with a lit top, shell 0.34 -> 0.215, and
  the near-fire puffs 0.30 -> 0.175 with less lift, so the column rises out of the fire
  instead of covering it.
- **MECHANIC CHIPS** (RAIN · SLOW REFILL / GAS CYLINDERS / SMOKE BANKS / EMBER STORMS) now
  sit at the front of the in-mission objective strip. Crosswind and fire spread are
  deliberately NOT repeated (timer panel / flight brief already say them) to keep it 2 lines.
- **LOCKED CARDS** dim by `saturate(.35)` instead of `opacity:.5` — text stays crisp.
- **SEARCHLIGHT** warmer, `pow(vU.y,3.4)` so it is bright only at the lamp, x0.62.
- **ROOFTOP TANKS** 0x6b5a4a -> 0x9a836c so they stop reading as holes in the roof.

### Still weak (start the next round here)
- **The dusk palettes are still too red.** After the wash fix the warm missions read as
  "orange monochrome" — the towers are all the same hue. They want a cool shadow side
  (a genuinely blue counter-light) so orange and blue play against each other.
- **The city floor is still flat at altitude.** The streets read from low altitude but from
  cruise height the ground between the block plates is a smooth plane; no kerb lines, no
  crosswalks, no puddles, no wet reflection in the rain missions.
- **Missions 2-15 have still never been flown by a human.** Only the autopilot has ever
  cleared them. The real difficulty curve is unverified and the first five are probably easy.
- **Liveries are still colour swaps only** — no tail number, decal or rotor-blur difference,
  so the 12/27/40-star unlock still does not feel earned.
- **No music, no heat shimmer, no rain-on-glass.** The audio is all one-shot SFX.
- **The lose screen still lists numbers** instead of showing the city you failed to save
  (the camera does orbit behind it, but the card covers all of it).
- **Smoke banks are still only a vision penalty** — no hidden blaze inside, no heat spike,
  no reward for working blind, even though the tip tells you to fly them.
- **fpsLo dips to ~38** in headless Chrome during a bucket drop (270 pooled particles spawn
  in one frame). Real hardware should be fine but the drop should be spread over 2-3 frames.
