# Hay Run - round notes

## Earlier rounds (summary)
**R1 - bugs, controls, camera, game feel.** Start screen, analog steering wheel, stable suspension
integrator, solid colliders with a spatial hash, chase camera, delivery sequence + stars, engine
audio, particles, milestone posts, first HUD.
**R2 - art direction.** ACES + bloom + grade pass, PMREM env on the shiny bits, sky shader with a
sun disc, three far hill rings, cumulus clouds, patchwork ground, textured road with ruts and a
shoulder, `groundH()` so nothing floats, crossed-quad grass with wind sway, tree canopies that the
camera cranes over, round bales, detailed tractor/trailer/barn, wood-and-brass HUD, painted dial.
**R3 - (kept the R2 world, tuned camera framing, off-road rumble, load warnings + GRIP bar).**

## Round 4 - focus: fun and depth. From "one endless drive" to a campaign of contracts.

### The 10 worst problems (found by playing, screenshots of every screen and level)
1. **There was no game.** One 850 m drive, same weather, same road, same 8 bales, forever. No
   levels, no goals, no fail state, nothing saved, nothing to unlock, no reason to play twice.
2. **No pressure and no skill test.** Crawl at 5 km/h and you still got 3 free stars; the stars
   only counted bales, so the fastest way to "win" was to stop.
3. **No risk/reward in the load.** Bales either sat still or fell off; recovering a dropped bale
   was free, and nothing made you decide anything.
4. **The world never changed.** No time of day, no weather, no hazards - the river was the only
   event and it was cosmetic.
5. **The river crossing was broken.** The bridge was a straight deck over a curving road (it stuck
   out over the water at an angle), the "water" was a pale box sitting *under* the valley floor so
   you drove over dry ground, and there was no splash or sound.
6. **The hay bales read as golden cardboard tubes** - saturated yellow, hard concentric rings.
7. **The countryside was one flat green sheet** up close: no landmarks, no crop texture, grass
   only in a 10 m band beside the verge.
8. **No juice.** No hit-stop, no floating score, no combo, no speed effect, and the sound never
   changed except the engine. No horn, no crash crunch, no splash, no countdown.
9. **The result card was a dead end**: "Play again" restarted the same thing. No next level, no
   menu, no stats, no medals, and there was no losing at all.
10. **The HUD never said what the job was.** No timer, no quota, no score; the only feedback was a
    warning banner.

### What changed
**Contracts (the whole game loop was rewritten).**
- `LEVELS[]`: 8 contracts, each adding one idea - 1 Morning Milk Run (6 bales, no hazards),
  2 Noon (bumps + first golden bale), 3 The Muddy Lane (mud + overcast), 4 Fallen Oaks (logs),
  5 Rain and Rush (rain, wet grip), 6 Golden Hour (low sun + cattle), 7 Fog on the River (mist,
  34 m fog), 8 Storm Night Delivery (night, rain, fog, everything, headlights).
- Every contract has a **quota**, a **clock** and a **load**; arrive over quota in time or the card
  is a FAIL ("Out of time!" / "Only 3 of 7 bales"). Stars: 1 = quota met, 2 = quota+1 or time left,
  3 = every bale, none lost, time to spare.
- **Score** = bales x150 x combo + 400 per golden bale + 100 x combo per 6 s of clean driving
  + 10/s time bonus + 600 perfect load - 100 per bale lost. Best score and stars per contract in
  localStorage; winning unlocks the next; `#all` unlocks everything.
- **Level select** on the title screen: 8 cards with stars, best score, lock state and a medal
  total; click or press 1-8; the menu scene previews the selected contract's weather.
- Result card: star row, bale row, a stats breakdown (bales / time / bonus / clean / lost /
  perfect), NEW BEST SCORE, and Next / Retry / Contracts buttons.

**New mechanics.** Golden prize bales beside the road (slow down next to one, it flies onto the
trailer, +400 and the load gets 7% heavier per prize - real risk/reward). Mud patches (grip loss,
brown spray, jolts, squelch). Fallen logs and boulders across the road (crunch, hit-stop, hay
explosion). Cattle that wander onto the road and only move when you **sound the horn (H)** (+100
each). Clean-driving **combo up to x4**. Countdown beeps + a red screen pulse in the last 15 s.

**Juice.** Hit-stop on crashes and bale loss, floating world-space score text (+400 GOLDEN BALE,
-100, +200 CLEAN, CRASH), a radial speed-streak + tunnel shader at speed, a red crash tint in the
grade pass, hay bursts, splash on the bridge, confetti on a win, and new Web Audio: horn, moo,
crunch, splash, mud squelch, countdown blip, fail buzzer, rolling rumble.

**Look fixes.** Bale textures rebuilt as muted straw with a rolled spiral cap (no more tubes);
ground got a tiled micro-detail texture; grass spread to 19 m and 13 clumps per side, flowers only
in patches; new landmarks (2 farmhouses, water tower, 8 haystacks, 7 hedgerow lines, 8 striped crop
patches); the river valley is now a real channel with the water in it, the bridge deck is built
from the road samples so it lines up with the road, with railings, stringers and abutments; per
contract sky/sun/fog/exposure, tinted unlit grass at night, headlights + fake light cones.
Camera keeps the whole rig in frame when the trailer jackknifes; body lean is clamped so the
tractor can no longer tip over on a verge. Golden bales get a marker pip on the route bar.

**Two old bugs found while testing:** `MAT.dirt` was never defined, so the lip of every road bump
rendered as a white slab in the middle of the road; and the mud decals were placed at
`groundH+0.11`, i.e. *under* the road strip, so they never showed at all.

### Still weak (start the next round here)
- **The route is still the same 850 m ribbon for all 8 contracts.** Only the weather and the
  hazard list change. Real variety needs at least 2-3 different road shapes (or shortcuts and
  side routes to the golden bales), which is the biggest remaining jump in depth.
- **Steering is still the only skill.** There is no gear/rev limit, no reverse-camera, no reason
  to lift off the throttle other than the load; a "slow into the corner" rule is never taught
  except by losing bales.
- **The prize bales are too easy to miss** - they sit 5-8 m off the road with no arrow or marker on
  the route bar. A minimap or a "golden bale 40 m ahead" chip would fix it.
- **The mud is barely visible** at speed (a dark decal on dirt) and gives no clear feedback that
  you are in it besides spray.
- **Sound has still never been heard** (headless): engine, horn, mud, splash, countdown all need a
  human listen, and the engine note is a single saw+sub that gets droning at speed.
- **Perf is only measured in headless** (60 fps reported, but Chrome throttles rAF there); the real
  frame cost of the 10k grass instances + composer + 5-tap speed shader is unverified.
- The start screen menu camera still crops the trailer at some orbit angles.
