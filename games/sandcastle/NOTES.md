# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. **14 foe kinds**, **19 beaches** + an **Endless Tide**
bonus mode, 5 bonus goals per beach, 3-card tide gift draft, 2 tide powers, 6 towers,
a **PEARLS meta shop** (6 permanent upgrades).
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, paths, draft, zoom,
  pearls, buy, ups, surf, ...).

## Rounds before R21 (summary)
- **R00-R06** built: 6 towers, wall-blocking AI, predictive lobs, pooled particles/chunks/rings/
  floats/HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop, camera rig,
  art direction (shader ocean, sand + bump, PMREM env, ACES, sky dome); content, unlock curve,
  score/medals/GOLD, mission strip, ambience, real terrain, end screens.
- **R07-R12** coast wobble, dunes, tide jelly, reef medic, beaches 9-15, ENDLESS TIDE, decor,
  tide powers, 3-card gift draft (12 perks), wave escalation, damage numbers, castle damage state;
  enemy models rebuilt; shared geometry cache; ART pass (ocean rewrite, surf ribbons, grading).
- **R13-R18** spitter goo / broodmother / sandhopper, camera pitch, beaches 16-19, bonus objectives
  with live HUD chips, king boss bar, streak multiplier, coastline-fit camera, toast column,
  end-card side panel, burrow TELEGRAPH, INKSQUID / LEECH / WARDEN, honest goal chips.
- **R19** PEARLS + TIDE SHOP (6 permanent upgrades), 8 build pads on a full ring, THREAT AURAS,
  sea hash fix, draft scrim, board refit to 720p.
- **R20** SEA rewritten as a real tessellated ring disc with `fwidth` footprint AA; SAND got
  large-scale colour breaks; end camera + win eruption rebuilt.
- **R21** RESPONSIVENESS: worn-sand crab lanes (instanced), pads rebuilt as sand not bullseyes,
  pad snapping + hover rings, keyboard placement (arrows + Enter), HUD stack de-overlapped,
  bigger damage numbers, camera "glance" at the burrows a wave is leaving from, money-denial
  shake on the shell counter, menu poster no longer touching the island.

## Round 22 (this round) — ART DIRECTION: kill the flat, grey, placeholder look
### The 10 worst things seen at the start of the round (menu -> build -> wave -> board -> win)
1. **No atmosphere at all.** The sea haze only started at d=52, past the far edge of the play
   frame, so every pixel of open water was the same saturated azure. The island read as a cookie
   on a flat blue table with no depth, and the frame had no light direction.
2. **The sand rendered as one flat pale-yellow value.** `sandTexture()` repeated **52x** across a
   23-unit island = one 512px tile per 0.44 world units. At the play camera that is sub-pixel, so
   every speckle, ripple and blotch averaged away. The single biggest reason the beach looked like
   paper, and it had been "fixed" three times with vertex-colour tricks instead.
3. **The lighting had no warm/cool split.** Neutral-white key + pale-cyan fill = every sunlit
   surface came out the same milky cream; only the shadows had colour.
4. **The castle was white plastic.** The one object the game is about was the least interesting
   thing on the beach — a porcelain wedding cake with cyan piping.
5. **Burrows were fat dark-brown DONUTS** on pale sand: the highest-contrast shape in the frame,
   reading as potholes or blobs of chocolate.
6. **A perfect lit ring circled the island.** The dune belt was a ring of *constant* width, which
   drew a smooth artificial ridge you could see from space, right across the build area.
7. **Two different UIs on one screen.** Goal chips were cold teal glass and the Tide Shop was a
   navy slab with ice-blue cards, sitting next to a board of warm cream beach cards. The shop and
   chips read as debug panels.
8. **Locked tower cards were flat grey slabs** with a cramped grey `B3` badge — half the build bar
   looked unrendered rather than locked.
9. **Every boulder was the identical cool grey**, which under a cyan fill read as grey placeholder
   stones dropped on a tropical beach.
10. **The surf lace stacked into a solid white plastic crust** around the whole island (worst on
    the far shore, a blob of toothpaste), and the CSS vignette had a visible elliptical edge.

### What changed
- **AERIAL PERSPECTIVE (sea shader).** Haze is now `pow(smoothstep(24,124,d),1.25)` at 94% toward
  a warmer horizon colour, plus a warm sun-side horizon bloom and a cool lift on the true
  distance. The water finally has a value range and the frame has air in it. The depth ramp was
  re-stopped: brighter, wider turquoise shelf, navy pushed out past d=20.
- **SAND RESOLVES.** Repeat 52 -> **13** (one tile ~1.7 m), bump 0.85 -> 0.42, roughness .95 ->
  .93, envMapIntensity .06 -> .16; the texture itself got two stronger low-frequency blotch layers
  and twice the wind ripples. Grain, ripples and shell flecks now read at every zoom, at any
  camera distance — no other change to the island was needed.
- **LIGHT GRADE.** Key 0xfff0cd @3.25, hemi 0x6fc8f0/0xd89a4e @.34, rim 0x7fd8ff @.42, bounce
  0xffb060. Sun side is gold, shadow side is blue.
- **CASTLE IS A SANDCASTLE.** Coarser sand map + bump on all three tiers, warmer values
  (0xfff3da / 0xefd49b / 0xb2814a) and a deeper, glossier teal trim.
- **BURROWS.** Shaft narrowed .66 -> .52 and sunk, mound widened to 1.62 and lightened to match
  the beach, lip warmed, plus a pale blown-sand collar so the mound blends in. It reads as a heap
  of sand with a slit, which is what it is.
- **DUNE BELT WANDERS.** Belt centre now follows `cr - 1.30 - .80 sin(2.7a) - .45 sin(5.3a) -
  .30 sin(8.1a)`, so the dunes come and go instead of forming a moat ring.
- **HUD ONE PALETTE.** Goal chips are cream driftwood plaques with a coloured spine (gold on
  track / green banked / coral lost); Tide Shop is the same cream with a cool pearl counter;
  locked cards are sun-bleached with a `BEACH n` pill instead of a grey slab.
- **DECOR.** Boulders get per-instance colour (sandstone / coral / olive). Surf lace dropped to
  .80/.26 so the coast is surf, not a plastic crust. Vignette ellipse widened and softened.

### Still weak (honest list for round 23)
- **The far shore still has a visible pale band** where the dune belt meets the flat interior.
  Softer than R21 but not gone; it needs a noise-driven, angle-varying *colour* break, not just
  height.
- **Crabs are still bright salmon blobs.** They are the most saturated thing on the beach and have
  no shell shading, no leg articulation and no wet highlight. The leech still reads as an egg,
  the squid still a lump.
- **Towers are tiny blue buckets on pale discs.** At the fit distance you cannot read what a tower
  is; the pedestal disc is still brighter than the sand it sits on.
- **Damage numbers still collide.** Two hits on one foe stack into an unreadable pile; there is no
  per-source colour and no crit size step.
- **The win confetti is still tiny** (0.24-unit chunks at 35 units) and lands off the top of the
  frame on the end camera.
- **Draw calls are still unbounded** (decor is instanced, but every tower/foe body is individual).
- **No post-processing at all** — no bloom on the sun glitter or the tower beams, no depth fade.
  A cheap bloom would pay for itself now that the sea has highlights.
- **Menu still uses a heavy dark scrim** over a now much brighter island; the poster and the
  beach are fighting again.
- Difficulty is still hand-tuned per beach; Endless scales HP linearly with no ceiling.
