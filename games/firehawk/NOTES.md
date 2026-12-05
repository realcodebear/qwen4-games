# FIREHAWK — firefighting helicopter

## Pitch
Hover a rescue helicopter over a burning dusk city and soak every rooftop fire before the
clock runs out or three buildings come down.
Loop: see a blaze (flame + smoke column + numbered HUD marker) -> fly it -> hover and soak it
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
fires resized, soak bar / minimap contrast fixed. **R12** street skirt, real facades, ambient
cut, lit smoke, sun dropped for raking shadows. **R13** HELI-TACK BUCKET DROP, SMOKE BANKS,
missions 14-15, CLEAN SWEEP bonus, camera pulled back. **R14** sun-core bloom fix, night
ground, rescue beacon, smoke columns, HUD decluttered, 4 LIVERIES, route numbers, difficulty.
**R15** THE WASH FIX (deeper fog palette, real S-curve grade, hotter key / colder ambient),
water jet widened, bucket drop rebuilt as particles, RAIN rewritten as LineSegments streaks,
soot smoke, mechanic chips in-mission, locked cards dimmed by saturate(), sky gradient fixed,
rooftop tanks lightened.

## Round 16 (this round) — focus: BUGS, CONTROLS, CAMERA, GAME FEEL

### The 10 worst problems, as seen on screen
1. **THE WHOLE CITY WAS ONE HUE.** Every warm mission was a peach monochrome: key light
   0xffab6a @ si*2.55, a warm hemi ground colour, a fill lerped 72% towards 0xffd8b0, warm
   street emissive and a warm grade on top. Concrete, roofs, kerbs and tarmac all came out the
   same peach, so nothing separated from anything and the fire had nothing to beat.
2. **"SOPRING BLAZE"** — a typo in the soak label, dead centre, at the exact moment you are
   aiming the water. Visible in every single spray frame.
3. **The water jet still did not say "water is hitting THAT".** Nothing on the ground reacted
   except a few white dots, so from 15-25 m you could not tell if the stream was on the blaze.
4. **Fires read as campfires.** A 6-11 m flame card on a 17 m block, with a small ground glow:
   you could fly past a "burning" tower and not believe it was on fire.
5. **The bucket drop was still a cloud of white balls** plus one flat ring — 35% of the tank
   and a charge produced no water anywhere on the ground.
6. **The camera felt like it was watching a toy.** Fixed 6 m nose lead regardless of speed, so
   at 17 m/s the frame was always 30 m behind the airframe; the chase lerp was a constant
   dt*6.0; and the heli NDC box (-0.26..0.34) let it drift to the top of the frame while
   climbing, right when you need to see the roof you are coming down onto.
7. **The chase cam was too far back** (26-44 m, up to 15 m up), which made the helicopter a
   40-px speck and the city unreadable at the moment you were flying it.
8. **Nothing answered the first key press.** No downwash, no rotor thump, no camera response —
   the first three seconds of every mission felt dead.
9. **Marker labels ran off the right edge** ("2 · 97m" half clipped — the diamond was clamped
   but the centred label was not) and hovering over a blaze printed **"1 · 0m"**.
10. **The fail screen showed three grey empty stars**, which reads as "you were RATED zero"
    rather than "no rating yet", and gave no reason to press RETRY.

### What I changed
- **THE COUNTER-LIGHT (fixes 1).** The key is desaturated (lerp 0.52 to warm white) and calm
  (`si*2.05`). `fill` is now a real COLD sky-blue directional (0x7fb0ff, intensity 1.35+night)
  from the anti-sun side, plus a new third `bounce` light straight down from the sky. The
  hemi ground colour is no longer warm, the street emissive went sodium-warm -> cool blue-grey
  and the far ground plane lost its brown lerp. The grade's shadow tint went from -10% blue to
  `lo = (0.78,0.93,1.22)` with `warm` 0.58 -> 0.72 and a lower highlight knee, so shadows are
  genuinely cyan-blue and the ONLY warm things left are the fire and the sunlit faces.
  Verified on missions 1 and 5 and the title screen — this is the biggest single change.
- **WATER IMPACT READ (fixes 3).** New `wetPatch` shader: a dark, glossy, ripples-and-rim wet
  sheet on the surface under the column, warm-tinted when it lands on a live blaze. Droplets
  went 9+9 -> 22+8 per frame, larger and brighter.
- **FIRES (fixes 4).** Flame card +25% (`7.8+heat*6.2` x `9.2+heat*11.4`), roof glow
  8+11 -> 10.5+14 m. A fully involved blaze now nearly fills its roof.
- **BUCKET DROP (fixes 5).** New pooled FLOOD system (5 wet-patch clones, spread + fade over
  1.5 s): a 15 m sheet on the landing roof plus a warm-tinted 11 m sheet on every blaze it
  hits, on top of the existing drop curtain / collar / steam.
- **CAMERA (fixes 6, 7).** The aim point now LEADS along the actual velocity vector (up to
  9 m) as well as the nose; the chase lerp speeds up while you are inputting (5.4 -> 8.8);
  the heli NDC box tightened to x ±0.30, y -0.20..0.24; base distance 26 -> 21 m with a much
  softer altitude term and a lower camera height.
- **INPUT JUICE (fixes 8).** Every change of throttle fires a rotor click, a 0.10 camera
  thump, 14 downwash puffs off the surface under the skids and a small shockwave ring.
- **Small fixes (9, 10).** Marker labels clamped to the safe box (78 px margins) and a blaze
  within 6 m now says "SPRAY IT" / "!! ON IT" instead of "0m". Fail screen shows
  "NO RATING EARNED · BEAT THIS MISSION TO UNLOCK THE NEXT". "SOPRING" -> "SOAKING".
- **MID-FRAME LIFT.** The counter-light initially pushed the shaded 40-120 m band almost to
  black. The cold fill went 1.35 -> 1.70 and the grade's shadow lift up a third, so the middle
  of the frame reads again without giving the orange monochrome back.
- Verified end to end: the in-game autopilot still clears mission 1 with 3 stars / rank A /
  5730 points; mission 5 (Blue Hour) and the fail screen checked; zero console errors; ~59 fps.

### Still weak (start the next round here)
- **Fires are bigger but still not on the BUILDING.** The flame card floats above the roof;
  there is no scorched/burning facade, no window glow spreading up the tower as heat rises,
  so a blaze still reads as "a fire on a roof" rather than "a building on fire".
- **The jet sheet is still faint at long range.** The wet patch fixed the impact read but the
  column between the belly and the roof is only obvious inside ~20 m.
- **Missions 2-15 have still never been flown by a human.** Only the autopilot has cleared
  mission 1. The real difficulty curve is unverified.
- **No music, no heat shimmer, no rain-on-glass.** Audio is still all one-shot SFX + rotor.
- **Liveries are still colour swaps only** — no tail number, decal or rotor-blur difference.
- **The lose screen still hides the city** behind the card (it orbits, but you cannot see it).
- **Smoke banks are still only a vision penalty** — no hidden blaze, no reward for flying them.
- **The wet patch / flood sheet can z-fight or float** over sloped rubble and collapsing
  buildings; it is placed on `surfaceBelow()` only.
