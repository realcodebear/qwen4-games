# EMBER WINDS — side-on balloon gauntlet

Hold SPACE (or mouse / finger) = burner, S = vent ballast, R = restart, M = mute, ESC/P = pause.
**TWENTY-THREE** paper-cut canyons PLUS an endless mode, **THE DRIFT** — a stream of short
**LEGS** (~620 m) that each pay a clear bonus. Fly the stone, ride the thermals, scoop embers,
thread the golden gates, dodge windmills / fire vents / wisps / crows / kiln fireballs / dust devils
/ cinder rain / THE BACKDRAFT / THE ARC / THE CRUSH / THE CINDER HOUND / THE MAW, grab the caged
lanterns, and light the beacon. **Three BOUNTIES per canyon** = the stars, a letter rank (D→S, shown
LIVE in the HUD), a best score per canyon, 6 balloon skins, endless best-distance record.
`#all` unlocks everything, `#lvN` jumps to a canyon, `#autoN` runs the dev autopilot.
`window.__eb` exposes startLevel / P / course / scene / world / st / AUTO.
Test line: `node shot.mjs games/balloon/index.html 3 "eval:[window.__eb.startLevel(0,false)]" wait:2500`

## Old rounds, condensed
- **R1-R6** — unplayable demo -> a real game: flight model, camera, menus, juice, HUD, skins; then
  content (geysers, mills, gates, wisps), a beat-based course generator, instanced buttes.
- **R7 / R12 / R17 — art direction**: stone fBm + butte textures, the balloon rebuilt (lathe profile,
  gores, crown, cables, burner), the light rig, instanced mesas, a lit cloud deck, UI recut from
  fired clay, bloom + a custom grade pass, ink outlines on lethal stone.
- **R8 / R13 / R18 — content**: crows, kilns, dust devils, cinder rain, lantern charms, THE BACKDRAFT,
  THE ARC, THE CRUSH; twenty canyons in all.
- **R9-R11, R15, R16 — readability and feel**: readable rings, `#floorshade`, one HUD panel, key-cap
  control row, a four-ember opening comb, ember magnetism, cast shadow, risk-pays shaving.
- **R14 — depth**: three named bounties per canyon that tick off live and become the stars, badges on
  the level-select card, chain milestones, slow-mo catch.
- **R19 — ENDLESS DRIFT**: streamed legs, distance banked into `P.legOff`, per-leg escalation.
- **R20 / R21 — playthrough polish**: screen-space camera anchor, burner moved into the open gap,
  PULL UP demoted, scoring re-balanced, tutorial dies on first burn, level select rebuilt.
- **R22 — art direction**: real `scene.fog`, bare snags, floor ripples, a near boulder field, the
  burner rewritten as an fbm fire shader, a fresnel rim, one instrument dock.
- **R23 — two new predators**: THE CINDER HOUND (perch -> AIM -> CHARGE -> SPENT) and THE MAW (a
  gravity well with an inward particle stream and ON-THE-EDGE score), canyons 21-23, eight new beats.
- **R24 — FUN AND DEPTH**: the live RANK ladder chip, drift legs cut 1150 -> 620 m, leg clears now
  pay a bonus + a heart every third leg, per-theme `STONE_BASE` rock, the MAW hum + edge bleed.

---

## Round 25 (this round) — PLAYTHROUGH POLISH: the world stops being one colour

### The 10 worst problems at the start of the round (from 11 screenshots)
1. **THE FLOOR WAS A BROWN SMEAR IN EVERY CANYON.** `groundTexture` mixed `hills[2]` halfway to the
   always-warm stone base and never used the theme's own `ground`/`grass` colour, so twenty-three
   canyons had a sandstone floor at different exposures. The bottom third of every frame — the
   largest area on screen — was the brightest, flattest thing in it.
2. **THE NEAR VALLEY WAS LIT LIKE THE CORRIDOR.** The vertex-colour falloff was only 44% and tinted
   generic blue, so there was no foreground/background separation: the eye had nowhere to rest and
   the lit play lane did not pop.
3. **THE HOUND WAS A RED BLOB** (owed since R23). Cause found this round: a 4.6-unit additive orange
   puff sat at z=+0.6, IN FRONT of the body, and bloom dissolved the whole silhouette into one disc.
4. **THE MAW WAS PALE PINK PLASTIC** (owed since R24). Two additive violet tori at 85% over a fat
   purple halo read as a glowing donut — a friendly object — for the thing that eats you.
5. **THE CHECKPOINT LANTERN WAS A FLAT CREAM EGG ON A STICK.** A plain emissive sphere with no
   surface at all; against the darkened floor it read as an untextured placeholder prop.
6. **TOASTS OVERWROTE EACH OTHER AND LANDED ON THE SCORE POPS.** Two messages in one second meant
   the second replaced the first mid-animation, so half the rewards were never read, and the pops
   clamped to 22% — exactly the banner's band.
7. **THE COMBO DOCK WAS UNLABELLED.** A bare bar over a bare "x2" pinned in the corner saying
   nothing about what either meant.
8. **141 LINES OF DEAD CODE** — eleven `if(false&&idx===N)` legacy layouts, flagged in nine rounds.
9. **THE ENDLESS CARD ON THE LEVEL SELECT WAS A HALF-EMPTY PANEL** as tall as a canyon card, with a
   one-line stat, pushing the whole grid down and hiding canyons 9+ below the fold with no scroll
   hint. "SKINS 1 / 6" was still a text counter, not swatches.
10. **THE FIRST DRIFT LEG STILL COST A HEART** before 10 s (re-observed: "AUTO-LIFT · 2 HEARTS LEFT"
    on canyon 21 at 8.5 s), so the hardest content is also the least forgiving.

### What changed
- **THE FLOOR IS BUILT FROM THE THEME (the big one).** `groundTexture` now composes from
  `T.ground` (34% hills, 30% stone) with a second cool stratum from `T.hills[1]`. Verified on
  screenshot: STONE ARCHES is a green dry pan under a blue sky and MEADOW DAWN is rose rock at
  dawn — two different worlds, not two exposures of one.
- **THE NEAR VALLEY NOW FALLS INTO SHADOW.** Falloff 0.44 -> 0.62 and the tint is the theme's own
  `hills[0]` at 42% value instead of a generic blue; `#floorshade` grew to 42% of the frame, deepens
  to .80 and carries two soft radial lobes so it reads as shadowed rock near the lens. The lit
  corridor is now the brightest thing in every shot, which is the whole point of a side-scroller.
- **THE HOUND READS AS A CREATURE.** The additive halo moved BEHIND the body (z -1.6, renderOrder 1)
  at 10% opacity, the wing emissive dropped to 0.06, and both wings gained a **hot trailing edge**
  strip so the beast silhouettes with a span instead of a lump.
- **THE MAW IS PAPER-CUT NOW.** A truly black core with an ink outline, a jagged **membrane annulus**
  of dark paper that OCCLUDES the world behind it, a pale cold rim torus, and both accretion rings
  converted from additive to dark stone-coloured standard material pushed to z -1.4 / -2.4 so depth
  order says "hole". The membrane and rim counter-rotate with the rings.
- **THE LANTERN IS A PAPER LANTERN.** New `lanternTexture()` — warm ribbed globe, hot centre, dark
  cage bands, fibre grain — used as both map and emissiveMap, so the ribs stay dark while the paper
  between them burns.
- **A TOAST QUEUE.** `toast()` now queues (max 3), each message gets a full 1.35 s beat, a bad-news
  toast jumps the queue and clears it, and identical messages just refresh. Score pops clamped to
  31-74% so nothing may enter the top of the frame the HUD owns.
- **THE COMBO DOCK IS LABELLED** — `CHAIN` over the meter over the multiplier.
- **THE DEAD BLOCKS ARE GONE.** 141 lines deleted, replaced by a one-line tombstone comment.

### Still weak — start the next round here
- **THE DRIFT'S "AMBER COLUMNS" BEAT IS BROKEN GEOMETRY.** In every drift screenshot there is a
  pale pink slab with a hard flat top hanging in the sky at the upper left, disconnected from the
  ground and unlit differently from everything around it. This is the ugliest thing in the game now.
- **THE GOLDEN GATES ARE GIANT UNREADABLE CIRCLES.** On canyon 21 two or three rings overlap and the
  balloon sits on top of one; there is no depth cue and no "you threaded it" beat at the moment it
  happens. They need to be visibly in a PLANE (a thin torus with a shaded inner wall), and a thread
  should pop.
- **CROWS ARE UNREADABLE SMUDGES** — a flock at 20 m reads as a row of tiny dark commas against dark
  rock. They need a lit underside or a pale wing bar.
- **THE LEVEL SELECT STILL NEEDS WORK** (problem 9 only half addressed this round): the endless card
  is still a full-height panel, there is still no scroll affordance for 23 cards, skins are still a
  text counter, and "not flown yet — start here" is repeated on all 23 cards.
- **THE FIRST 120 m OF A DRIFT LEG IS STILL NOT GENUINELY SAFE** — the auto-lift assist still fires
  inside 10 s on canyon 21 and leg 1. Needs a real grace window.
- **THE MAW'S PULL IS STILL UNTESTED VISUALLY**: the new membrane has not been seen in a screenshot
  yet (canyon 22 was shot before the maw came into frame). Verify it reads as a hole and not as a
  dark ball, and that the ink outline does not z-fight the core.
- **THE BOTTOM CENTRE OF THE FRAME STILL HAS A LIGHT TAN SLAB** — a near boulder catching full sun
  just above the dock. It is the last bright patch left; it should be pulled into the shade ramp.
- **STILL OWED FROM R22**: a sky with a sun disc and soft cloud decks, mid-distance stone detail,
  and the backdraft's flat leading edge.
- **THE HOUND STILL ONLY EVER CHARGES HEAD-ON.** A diagonal or a two-pass charge would make the
  dodge a decision instead of a reflex.
