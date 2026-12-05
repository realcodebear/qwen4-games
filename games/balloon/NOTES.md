# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**SEVENTEEN** paper-cut canyons PLUS an endless mode, **THE DRIFT**. Fly the stone, ride the
thermals, scoop embers, thread the golden gates, dodge windmills / fire vents / wisps / carrion
crows / kiln fireballs / dust devils / cinder rain / THE BACKDRAFT, grab the caged lanterns, and
light the beacon. **Every canyon carries THREE BOUNTIES**; 3 stars + a letter rank + a best score
per canyon, 6 balloon skins, endless best-distance record.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO for testing.

## Old rounds, summarised
- **R1-R6** — unplayable demo -> a real game (flight model, camera, menus, juice, HUD, skins),
  then content (geysers, mills, gates, wisps), a beat-based course generator, a colour pass,
  real 3D instanced buttes.
- **R7** — art direction: stone fBm texture, cool accent light rig, 3-layer aerial perspective,
  the balloon rebuilt (lathe profile, gores, crown, cables, burner, flame), sky de-striped.
- **R8** — crows, kiln statues + fireballs, dust devils; 4 new canyons; THE DRIFT; deaths name
  themselves; hazard voices; fairer openings.
- **R9** — readability + juice: readable rings, `#floorshade`, toasts out of the play area,
  one consolidated HUD panel, best-score chip, combo drain bar, loss panel names the killer.
- **R10** — bloom + a custom grade pass, lethal stone as the brightest warm thing with an ink
  outline, the cloud deck rebuilt as a ceiling, mill sails / gate halo / summit beacon rebuilt,
  fog pulled back, UI de-cluttered.
- **R11** — the near shoulder layer was inside the flight lane; pushed back, hazed cooler;
  camera lead and vertical framing re-tuned.
- **R12** — ART DIRECTION: bedded stoneTexture, real butte wallTexture, the painted far range
  deleted, sky re-graded, dune relief + a dry wash + scree fans, the cool accent moved into the
  LIGHT RIG, night is night again, every UI panel recut from fired clay.
- **R13** — cinder rain, THE BACKDRAFT, caged lantern charms (AEGIS / MEND), 2 new canyons,
  2 new skins, 5 new course beats.
- **R14** — FUN AND DEPTH: three named bounties per canyon that tick off live and become the
  stars, banked badges on the level-select card, risk-pays shaving, chain milestones, slow-mo on
  the beacon catch, and the colour reset (cool accent out of the albedo, terracotta rock).
- **R15** — HUD legibility pass: bigger bounty plate, key-cap control row, goal in two lines.
- **R16** — BUGS / CONTROLS / CAMERA / FEEL: the burner no longer dies in six seconds, a
  four-ember opening comb on every canyon, ember magnetism, the balloon is the camera anchor,
  a cast shadow under it, PULL UP is loud, the bottom UI de-cluttered, end panels fixed.

## Round 17 (this round) — ART DIRECTION: LIGHT, COLOUR, COMPOSITION

### The 10 worst problems (screenshotted first, judged harshly)
1. **A giant lavender RECTANGLE across every frame.** The far range was one 700-unit textured
   PLANE tinted `0x9c8cb8` at 86% opacity. Flat and unlit, it rendered as a hard-edged lilac slab
   with a straight top edge, brighter than the sunlit rock in front of it. The single most
   debug-looking thing in the game.
2. **The cloud deck was INVISIBLE.** R16 darkened it to a violet mass against a violet sky, so
   the CEILING — a gameplay boundary — could not be seen at all in dawn/dusk/amber canyons.
3. **The envelope clipped to flat white.** 3.0 sun + 1.55 hemi pushed the cream gores past 1.0;
   the balloon was a white egg with no shading in every single screenshot.
4. **Every warm canyon's sky was one flat magenta.** The stops plateaued on `sky[1]` for 20% of
   the frame with no horizon and no light source, so the sky was a purple wash.
5. **DAWN was mauve, not dawn.** Its hill palette was violet, so the rock came out purple and the
   whole frame was one hue with no warm/cool contrast.
6. **No composition at all.** The frame was a flat top-to-bottom wash: the brightest large area
   was empty sky, the bottom was as bright as the play area, and nothing had a foreground.
7. **The golden gate was a flat 2D donut** with a muddy brown hole in it — one thin torus plus a
   blurry halo sprite. The most placeholder object in the game, and it is the main reward.
8. **Every ember was a blurry orange bokeh circle.** A 3.6-unit soft puff at 55% opacity swamped
   the crystal, so the thing you fly 300 m to collect had no shape.
9. **NEON GREEN in a terracotta world.** The success colour (`#8ef2a0`) was on the start toast,
   every bounty tick, the chain pops and the S rank — the most off-palette thing on screen, and
   it fired on every canyon start.
10. **Score pops were unreadable** (24 px under a 3 px dark stroke, faded by 40% of their life),
    and the end panels printed TIME/BEST and SCORE/BEST SCORE twice each.

### What changed
- **THE FAR RANGE IS GEOMETRY NOW.** The lavender plane is deleted; the horizon is a fourth
  instanced mesa layer at z=-112 with crests at 20-52 m, washed 58% into the valley haze. Real
  silhouettes with lit and shadow faces, no rectangles anywhere.
- **THE DECK IS LIT FROM BELOW.** Row order inverted: the lowest, nearest billows are a warm lit
  underside, the rows stacked above fall into cool shadow. The ceiling is now unmistakable in
  every theme, and NIGHTFALL's moonlit deck is the best-looking thing in the game.
- **THE LIGHT RIG IS LOWER.** Sun 3.0 -> 2.35, hemi 1.55 -> 1.10, plus a filmic shoulder in the
  grade pass (`c/(1+c*0.16)`) before anything else. The envelope keeps a lit side, a mid tone and
  a violet shadow side; the gore print is readable again.
- **THE SKY HAS A VALUE STORY.** Four zones (deep zenith / violet middle / hot rose break / amber
  horizon line), a broad warm bloom painted at the horizon, the desaturating haze cut from 18% to
  11%, and the upper seven eighths pulled down 30% so the sky is never the brightest thing.
- **COMPOSITION IS IN THE GRADE PASS.** A cool darkening over the top eighth, a warm deep shadow
  across the bottom fifth, and a warm haze band on the horizon line. The eye goes to the middle
  third where the balloon and the hazards are, and the HUD sits on a matte instead of on dune.
- **DAWN AND DUSK ARE WARM ROCK AGAIN.** Both hill palettes rebuilt to rose/terracotta so warm
  stone sits against cool air.
- **THE GOLDEN GATE IS A REAL OBJECT.** A chunky gilded torus, a dark inner lip for thickness,
  four slowly-orbiting rivet bosses, and a swirling additive veil (ripples + rays) stretched
  across the opening that says "fly through this". The halo was cut from 0.34 to 0.22.
- **EMBERS ARE CRYSTALS.** Flat-shaded facets, hotter emissive, halo 3.6 -> 2.5 units at 55% -> 40%.
- **THE PALETTE HAS ONE SUCCESS COLOUR.** Kelly green became teal-mint (`#8ff0d8`), the
  complementary of terracotta — it reads as "achieved" without leaving the world. The good-toast
  is hot gold on a lit clay plate.
- **TYPE.** Score pops are 27 px / weight 900 with a 2 px outline and hold 62% of their life at
  full opacity. The toasts dropped from 21 px to 17 px so they stop shouting over the play area.
- **PAPER CLOUDS.** The sky smudges were plain white puffs at 42%; they are now warm, additive and
  26% — atmosphere instead of stains.
- **THE MENU MATTE IS LIGHTER** (46-78% black -> 24-60%), so the one good-looking thing in the
  game is visible behind the card.
- **BUGS.** Canyon 8 shipped THE LAST ASCENT's tip and the game's own title eight canyons early —
  it is the dusk overture now. The fail-only bounties (NO HITS / FIREBREAK / CLEAN SKIES) were
  BANKED on frame one, so the HUD showed a green tick next to the word LOST; they are now judged
  at the beacon and lost the moment they break. The end panels no longer print the same number
  twice.

### Verified this round
Start screen, level select, MEADOW DAWN (low and high flight), STONE-tier dusk canyon 8,
NIGHTFALL, THE MILLS, THE BACKDRAFT, THE DRIFT, a **WIN** panel and a **LOSS** panel, plus a
five-canyon rapid cycle. **Zero console errors** on every run.

### Still weak (start the next round here — be blunt)
- **THE DRIFT is still not endless** (1150 m, generated once) and still has no bounties.
- **THE BACKDRAFT still reads as a flame COLUMN, not a WALL** (flagged R13, R16, still true), and
  the autopilot still loses it. It wants a scrolling noise front face plus embers rolling along
  the ground ahead of it.
- **The upper-middle of the frame is still a large empty sky field** in the low-flying and
  dusk-canyon shots. The new far mesa layer is so hazed it barely registers; it wants value, not
  just distance.
- **The trees are brown lollipops** and the ground pebbles are grey dots. Nothing in the foliage
  pass has been touched since R7; they are the last obviously-placeholder assets in the game.
- **Bounties are hand-authored, not level-aware**, and the ember bounty label can print a stale
  count ("GATHER 8 OF 9" while ticked at 9/9).
- **No difficulty tuning data**; the autopilot wins most canyons with 3 hearts, a human does not.
- **Dust devils still read as translucent plastic and crows still read as bats.**
- **No music variation**, and nothing musical for the two newest hazards.
- **~140 lines of dead `if(false&&idx===N)` legacy layout code** are still in the file.
