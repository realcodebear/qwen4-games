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

## Still weak (start next round here)
- The catch leap is quick (1 s) and small on screen; a slower arc + rod-lift + weigh-in card would
  sell the reward more.
- Fish are visible only as shapes under the surface; a per-species silhouette pop (fin breach,
  flash) at strike moment would make species readable before the hook.
- No wind/line drift; bobber never moves horizontally. A slow drift + reel-adjust would add skill.
- Storm rain is thin in screenshots (1px lines); could go 2px or additive.
- Sound mix untested by ear (headless). Fight duration for Catfish (~14 s) may drag.
- No touch controls; mouse-only play on mobile is impossible.
- Level 5 (storm) never verified winnable end-to-end by the bot (CI runs kept stalling).
