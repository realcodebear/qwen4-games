# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. **14 foe kinds**, **19 beaches** + an **Endless Tide**
bonus mode, 5 bonus goals per beach, 3-card tide gift draft, 2 tide powers, 6 towers,
a **PEARLS meta shop** (6 permanent upgrades).
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, paths, draft, zoom,
  pearls, buy, ups, surf, ...).

## Rounds before R20 (summary)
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
- **R20** SEA rewritten as a real tessellated ring disc with `fwidth` footprint AA (killed the
  square water patches); SAND got large-scale colour breaks; end camera + win eruption rebuilt.

## Round 21 (this round) — RESPONSIVENESS: what the beach looks like and what the cursor does
### The 10 worst things seen at the start of the round (played menu -> build -> wave -> draft -> win/lose with real input)
1. **The build pads were eleven navy BULLSEYES covering the beach.** R19's "dark halo under a
   bright amber rim" made the pads the loudest objects on the island — louder than the castle,
   the burrows and the foes combined. The beach read as a target range, not sand.
2. **Nothing on the beach told you where the crabs walk.** No lanes, no paths, no wear. The whole
   fight happens along invisible lines from the burrows to the keep, so you could not plan a
   layout and the island read as an empty plate with holes in it.
3. **Every build fired a 30px letterspaced "BUCKET CANNON BUILT" banner** straight across the top
   of the island, on top of the wave-briefing pill. It happened on every single placement.
4. **The top-centre HUD was four independently positioned blocks** (#foes 62, #msg 96, #bossbar
   104, #sub 150) that overlapped each other and buried the far beach.
5. **Damage numbers were unreadable.** 19px base with a 4.5px stroke on a 30-unit camera: pale
   smudges over pale sand.
6. **Placement was clumsy.** The ghost stuck to the raw mouse point, so you had to hunt for the
   centre of a pad, and clicking near a palm gave a red BLOCKED arc you could not act on. No
   keyboard placement at all (open since R11).
7. **No hover feedback.** Pointing at a tower changed nothing but the OS cursor, so clicking one
   felt like a lottery (open since R20).
8. **"Not enough shells" answered in the wrong place.** One small amber word over the sand, while
   your eyes are on the shell counter.
9. **The camera sat perfectly still at the wave start**, the most important moment in the game,
   while foes crawled in behind a wall of HUD text.
10. **The menu poster and the island overlapped** — the PLAY button sat on the beach and the key
    pills crossed the palm line.

### What changed
- **WORN SAND LANES (new system).** Every burrow now leaves a trail of packed, damp footprints
  running to the keep: one `InstancedMesh` (max 560, one draw call), positions baked at level
  start with a sine wiggle so they do not read as ruler lines. This is the single biggest
  readability change in the game — you can now plan a wall line before the wave fires, and
  Endless Tide with 7 burrows looks like a real crab runway.
- **Pads rebuilt as sand, not targets.** A damp-sand imprint, a lighter packed centre and a pale
  wind-blown lip; the amber rim only appears when a card is actually in your hand. Contrast now
  comes from the dark imprint against pale sand instead of a neon ring, so they read without
  shouting. A new per-pad `hi` value eases in/out (12/s), which is what makes the next two
  features possible.
- **Snap + hover.** With a card in hand the build point snaps to the nearest FREE pad within 2.4m
  in both `pointermove` and `pointerdown`, so the ghost and the click always agree; the cursor
  becomes `copy` over a pad. With no card in hand the pad under the cursor still lights up, and a
  tower under the cursor gets a warm range ring (`hoverRing`) before you click it.
- **Keyboard placement.** Arrow keys step the build cursor around the pad ring (scored by screen
 -space progress along the arrow, sideways drift penalised), Enter buys. Listed on the menu and
  in the in-game hint.
- **HUD stack fixed.** `#foes` 58 / `#msg` 84 (now a compact glass pill, 20px) / `#bossbar` 118 /
  `#sub` 160 (max 560px, wraps). Nothing overlaps, the island keeps its top third. "X BUILT" is a
  left-column toast now, not a banner.
- **Damage numbers**: base 19 -> 24px, stroke 4.5 -> 3.4px, big hits 1.35x. Readable at a glance.
- **Camera glance.** `camGlance(x,z,amt,dur)` biases the focus drift toward the burrows a wave is
  actually coming out of (read from the spawn queue) for 1.25s, easing out over the last .45s.
  Strong enough to notice, weak enough (still clamped through the existing 2.2-unit drift limit)
  that the island never swims.
- **Money denial** now shakes and reddens the shell counter itself (`#shellbox.deny`) and says
  "NEED n MORE" — the shortfall, not the price.
- **Menu**: title 66 -> 54px, tighter rhythm, camera d 42 -> 43 with view-lift -116 -> -152, so
  the poster and the island no longer touch.
- Wall tower panel no longer prints "HP 280 / 280" twice.
- Verified headless with real input: menu -> board -> beach 1 (mouse clicks snap onto pads and
  place) -> wave at 1x with readable damage numbers -> draft -> BEACH HELD 3 stars GOLD ->
  Retry; endless tide with 7 burrows; beach 13 mid-fight; pause/resume; lose card.
  **Zero console errors, 60 fps, 219-535 draw calls.**

### Still weak (honest list for round 22)
- **Draw calls are still unbounded and uninstanced.** 535 on beach 13 mid-wave. The lanes are
  instanced; the decor (grass, rocks, shells, starfish), the burrow clods and every tower/foe
  body are still individual meshes. This is the last big architectural gap.
- **The leech still reads as an egg.** Pale ovals with no segments, no wet trail decal. The squid
  is still a lump too. Auras say what they do; the bodies do not.
- **The paths are geometry-free** — they do not react to anything. Enemies do not actually walk
  the lanes (they beeline, and walls reroute them), so on a beach where you wall the lane the
  trail is a lie. A cheap fix would be to fade a lane segment when a wall blocks it.
- **No countdown ring on the tower itself** for an ink jam (only drips), and towers have no
  level pips readable from the play camera.
- **Draft cards still have no rarity and no stack count**; picking the same perk twice gives no
  hint. The draft scrim is still too weak — world-space float text bleeds through the title.
- **The win confetti still reads small** from the end camera (0.24-unit chunks at 35 units).
- **Pearl economy still untested** past a handful of clears; MOON TIDE at 70 is a guess.
- **Difficulty is hand-tuned per beach**; Endless scales HP linearly, so a strong build faces no
  ceiling and there is no optional-hard mode.
- The ambience never changes with the fight, and the locked beach cards still put the lock glyph
  on its own cramped line.
