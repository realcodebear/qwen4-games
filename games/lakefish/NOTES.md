# Lakefish — notes (marathon 25)

## Pitch
**Hook:** you are an angler on a wooden dock at golden hour on Glasswater Lake. Hold to charge
a cast, watch the bobber land, wait — then a fish STRIKES and you have ~1 s to click. The fight
is a tension-duel: hold to reel while the fish is calm, ease off the instant it surges (red bar,
rod bends, line vibrates) or the line SNAPS. Land it and it leaps out of the water into your hands.
**Core loop:** cast -> wait/strike -> tension fight -> catch card + sparkles -> trip goal ticks.
6 trips (levels) with goals (catch N / species / points), timers, 1-3 stars, best scores, unlocks,
`#all` unlock. Night-lantern level, storm level (waves + rain + thunder), a rare Golden Koi with a
sparkle trail that darts away if you rush it.
**Why it's different:** no existing game is a fishing/sports-cast game; controls are mouse-only
(no keyboard steering anywhere else in the roster); camera is a dock over-shoulder that leans into
the bite; art is painterly dusk (amber sky, teal water shader, paper-cut pines) — none of the farm/
neon/toy palettes.
**Earlier mistakes it avoids:**
- Camera never enters geometry (open lake, fixed dock anchor; fight cam placed on the far side of
  the fish from the pier so the player never blocks it).
- All particles are the pooled soft-sprite Points shader (aColor/aSize/aAlpha), never square blobs.
- Every hazard/beat is telegraphed: nibble = dip + tick + ripple; strike = big dip + "!" sprite +
  gold ripple + STRIKE overlay + 2-tone sting; surge = bar turns red zone + rod bend + splash.
- Difficulty numbers: bite is guaranteed within ~8 s (pity attractor), fight win needs ~40 % duty
  cycle of correct reeling; level 1 auto-play (headless demo bot) wins with ~25 s to spare.
- One writer per fact (G.score/G.caught/G.species updated only in finishCatch; HUD reads them).
- No per-frame allocation: particles/ripples pooled, line is one BufferAttribute updated in place.

## What is built
- Full 3D world: shader water (2-sine waves, fresnel, analytic normals, sun glitter), gradient sky
  dome, sun/moon glow, drifting clouds, instanced pine forests x2 rings, hills, sand/grass shore
  rings with vertex lumps, wooden dock + posts + lantern, rowboat, low-poly angler with rod.
- Fishing system: charge/aim arc preview, parabolic cast, bobber with wave-locked bobbing + dips,
  catenary line (22-pt buffer, tension-coloured, vibrates), 5 fish species with distinct size/
  colour/fight pull/spookiness, wander->attract->inspect->nibble->strike->fight AI, surge scheduler,
  tension model (hold 135/s toward 135 in surge vs 75/s decay), snap + flee + pity logic.
- Fight camera pulls to the far side of the fish; land = quadratic leap arc to the player + splash
  droplets + gold sparkle burst + flash + hit-stop + camera shake + "+pts" floating text.
- Weather/palette system: day / night (fireflies, lantern halo, moon path) / storm (2.6x waves,
  rain line-segments, random thunder + flash + shake).
- Full meta: start screen, level select with stars/locks/best (localStorage), win panel with stars +
  time bonus + catch list, lose panel, Esc to menu, `#lvlN`, `#all`, `#demo` autoplay bot.
- Web Audio: filtered-noise water lap, cast whoosh, plop, nibble ticks, strike sting, clicky reel
  loop (LFO-gated square), snap, splash, catch arpeggio, win/lose jingles, birds, thunder.

## Round 1 (bug / control / camera / feel pass)
Ten worst problems found by playing with shot.mjs, and what was done:

1. **The rod pointed down into the water.** `rodPivot.rotation.x=-2.35` aimed the blank at the
   lake bed; the "fishing rod" read as a stick glued to the angler's hip and no cast ever looked
   like a cast. → Rod rebuilt (`ROD_REST/-1.15`, `ROD_BACK`, `ROD_FWD`) with a grip, a bent tip
   segment (`rodBend`), a real reel; charge winds it over the shoulder, the cast whips it forward,
   tension bends the tip.
2. **Camera hid the action.** Dead-centre behind the head, 20 m from a 2 cm bobber; the fight cam
   swung to the far side of the fish so you saw neither fish, rod nor line. → Whole camera rewritten
   per state: over-shoulder while aiming, a dolly-in beside the bobber while waiting, a 3/4 close-up
   on the fish during the fight that tightens as it comes to the pier, and a framing leap cam on the
   catch. FOV animates per state; shake is now squared so it snaps instead of wobbling.
3. **The fight was unreadable and unfair.** Holding through a surge snapped the line in <1 s with no
   warning, and the fish was invisible. → Surge machine is now `calm → warn (0.6 s telegraph) →
   surge`, the bar turns red and shouts "!! SURGE — LET GO !!", the rod bends, the fish breaches.
   Added a **LINE** durability bar (red tension frays it, it regenerates) instead of an instant snap,
   plus a **REEL** progress bar so you can see the fish coming in.
4. **Fish were literally invisible** (water alpha .93 and everything below the surface is
   depth-rejected). → Water alpha .82, fish swim shallower, hooked/biting fish skim the surface,
   every fish has a soft dark **shadow blob** on the surface that fades with depth, fish models are
   1.35× bigger with a bit of emissive so they read in shadow.
5. **Water was a milky plaid.** Fine ripples fed a pow(320) specular → a moiré grid over the whole
   lake, plus a huge soft sun blob. → Shader rewritten: smooth swell normal for the sun path
   (tight pow 700), distance-faded low-frequency ripples only for glints, and a cheap sky-gradient
   reflection instead of a flat fresnel wash.
6. **Dead time after casting.** Nothing happened for 5-14 s; no fish was even heading for the lure
   (the attraction roll was per-frame against a random nearest fish). → `pickBiter()` chooses a
   candidate the moment the lure lands (preferring the level's target species) and it swims in, so
   you watch a shadow approach; two telegraphed nibbles, then the strike. Guaranteed bite.
7. **The catch paid almost nothing visually.** → 1.4 s slow-motion leap (time scale .28→1), a big
   arcing jump into the angler's hands with droplets + gold sparkles, and a weigh-in **card** with
   species, random cm/kg and a size bonus (up to +60 % pts).
8. **Props read as bugs.** The lantern was a black slab; the boat was a brown blob. → Lantern is a
   brass-and-glass lamp with bars and a real halo; the boat is a proper hull with gunwales, thwarts
   and oars. Hills desaturated and pushed back, fog pushed to 150-620 so the lake stops being a
   haze wall.
9. **Strike was unreadable.** The "!" sprite was a giant pale blob, the bobber sank completely
   underwater, ripples were 5 m hard-edged wireframe rings. → New crisp "!" texture, bobber floats
   *above* the surface and dips, ripples are soft additive annulus textures at 1/3 the size, STRIKE
   text 64→46 px.
10. **Storm rain was invisible** (drops spawned *behind* the camera) and the sun disc stayed lit.
   → Rain spawns in the view frustum, longer streaks; the sun is dimmed to a grey disc in a storm.
   Also fixed: the auto-play `#demo` bot (it was a broken setTimeout chain and logged to console),
   HUD stacking (fname / REEL / LINE / tension no longer overlap), and the fish-shadow depth sort.

Verified with the built-in bot: level 1 is winnable end-to-end (2-3 fish / 60 s), night and storm
levels render, zero console errors.

## Still weak (start next round here)
- **No touch input.** Still mouse/keyboard only — a phone can't charge a cast properly.
- **The far water is still a pale haze band** near the horizon; the reflection is physically right
  but reads washed out. Needs a proper graded reflection or a darker horizon sky colour.
- **The fight camera loses the angler.** You never see the rod bending, only the fish and the bars.
  A wider 3/4 that keeps the pier in frame would sell the strength of the fish.
- **Fish species still look alike** at a glance (all are spheres with a cone tail); a per-species
  silhouette (catfish whiskers, koi long fins) would make the goal readable before the hook.
- **No line drift / wind.** The bobber never moves horizontally, so casting is pure distance.
- **Audio untested by ear**; the reel loop and surge sting may fight each other.
- **No combo / streak reward**, and the lose screen never tells you what went wrong (snapped line
  vs ran out of time vs missed strikes).
- Levels 4-6 have never been *won* by the bot, only rendered; difficulty beyond level 3 is guesswork.
