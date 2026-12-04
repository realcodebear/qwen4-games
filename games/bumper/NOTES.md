# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 7 — art direction: lighting, materials, colour, composition (this round)

Briefed as **visual quality: nothing may look placeholder, flat or debug-like**.
I shot the menu, the whistle, driving, drifting, boosting, a KO, a round win,
round 4/5 with hazards, the close camera, pause and the win panel, and looked at
every PNG like a harsh reviewer.

**The 10 worst problems, and what I did**

1. **The toys read as coloured blobs in a white doughnut.** The fat bumper ring
   was cream, so the single brightest thing on every car was a ring, and the
   body/head/ring were three fields of the *same* hue. Re-built the car in two
   values: the **bumper ring is now the team colour** (the widest, first thing
   you see), the **body is ivory** with team-coloured cowl/deck panels, a cream
   spine stripe, an ink chevron, and the **helmet got a cream brim and a cream
   cap stripe** so it separates from both the ivory body under it and the
   coloured ring around it. Head skin deepened so the face reads. The close
   camera now shows genuine toy bumper cars.
2. **The floor was a washed-out cream disc.** New printed playmat: a warm radial
   base gradient (butter → sand → tan), 24 sunburst panels with a coral tick
   every sixth, thin printed panel seams, **two cool teal guide rings** with
   cream pips (cool against all the warm, so they read as markings and as a
   distance cue), and the inner wash cut from 0.55 → 0.26 alpha so the middle
   is no longer bleached.
3. **The centre medallion read as a hole punched in the floor.** The navy outer
   ring I put in first did exactly that; it is now a bright printed sunflower
   (mango → cream → gold, ink-outlined red star, candy petals).
4. **The battle decals looked like mould.** Grey-brown smears with random radial
   scratches. Recoloured to a clean printed "pow" starburst in warm orange at
   even alpha, scuffs thinned to a single low-alpha rubber line, lip scrapes
   reduced to three tidy strokes.
5. **The lip was mush.** The danger stripe was 1.9 units of red/cream eating 18%
   of the radius, and it sat straight on the white curb. It is now 1.35 units
   over 32 wedges with a **dark rubber tyre band** tucked under the coping, which
   is what actually separates the plate from the curb.
6. **The sea was a flat mid-blue with no depth.** Deeper `deep`, richer `mid`,
   the turquoise halo pulled in tight, and the foam collar rebuilt: a bright
   wobbly lip hugging the platform plus **two further broken foam rings** out at
   +3 and +8 units, all animated. The water now has structure at every radius.
7. **The lighting was flat and the bloom was invisible.** Key light warmed and
   lifted (1.98), sky bounce re-tinted, **cool rim light nearly doubled (0.45 →
   0.85)** so the toys separate from the bright floor, warm under-kick up.
   The real bug: the scene renders in **linear HDR** before the OutputPass
   tone-maps, so a sunlit cream floor is far above 1.0 — the old threshold 1.35
   caught nothing, and my first attempt at 1.02 turned the whole plate into a
   white blob. It is now strength 0.34 / radius 0.55 / **threshold 1.75**, with
   exposure pulled 0.92 → 0.84 to buy back the headroom.
8. **The bottom HUD was one long empty bar.** Rebuilt as a printed keycap
   (`SPACE`) + BOOST label + **segmented** gauge, with a separate `SHIFT /
   DRIFT` keycap sticker beside it. Narrower, and it now says what the keys do.
9. **The banner covered the round-win cards.** `#banner` moved from top 24% →
   34%, so "ROUND WON!" no longer hides the last car's face at the moment you
   want to see it.
10. **Menu junk and dead keys.** AI `WHOAH!`/`AAAH!` pops were firing over the
    menu sheet (both are now gated to `play`/`roundEnd`), and pressing **W/A/S/D
    or an arrow on the menu did nothing** — any driving key, Space or Enter now
    starts the match. The YOU pennant was 2.15 units and sat on top of its own
    car; it is 1.55, 86% opaque and a little higher. Oil slick base lightened
    from near-black to a pale petrol blue so it stops reading as a hole.

Re-tested clean: **no console errors** on menu / play / drive / boost / KO /
round win / pause / close cam / round 4 / round 5, **60 fps** throughout.

## Still weak (honest list for round 8)

- **The camera framing is still not cinematic.** The fit solver is correct but
  the lean (±0.34 R) throws the arena off-centre while the frame keeps a wide
  band of empty sea on the far side, and the near lip very nearly touches the
  bottom edge in a tight fight. It needs a composed target (bias by who is
  attacking) and a smoothed distance so the floor stops breathing.
- **The sky and horizon are never in shot.** Everything above the arena is more
  sea, so the "floating over the sea, clouds below" fantasy barely lands. A
  lower pitch, or a horizon band with clouds/islands, would sell it.
- **Two `WHAM!` pops can still land on top of each other** when two cars collide
  in the same place; the separation box only looks at other live pops, not at
  the collision point.
- **The power-up crates are plain white boxes with a letter.** The weakest mesh
  in the game up close.
- **No music bed**; the engine hum plus one-shots is all there is, and nothing
  has been checked by ear.
- **The AI still has one tactic** (line up centre-side, shove outward);
  personalities differ only by error and boost frequency.
- **Score attack is still unbalanced by measurement**, and power-ups still do
  not make you plan a route.
- **The arena floor's sunburst is subtle at gameplay distance** — it reads as
  concentric rings more than as a printed wheel. Could take one bolder accent.
- **No touch / gamepad input**, no difficulty options, no way to jump to round 3
  of a cup you are stuck on.
- **The `#end`/`#lose` QA hashes fake the KO counters**, so the panels show 0
  knockouts — it hides real end-panel bugs.

## Older rounds (summary)

- **Round 6** — camera fit-everything solver (separate X/Y goals, ±0.34 R lean),
  cars 12% bigger and every cup ~10% smaller floor, slower top speed, 1.15 s
  teeter window + slow-mo dip + climb-back hint, battle decal layer under the
  danger stripe, conic speed-streak overlay, softer hit flash, AI idle bubbles.
- **Round 5** — speed/steering retuned, "YOU" pennant, softer danger vignette,
  max two pop-ups, teeter clear of the coping, AI idle stations, real KO
  scoring, "you're out" chip + spectate camera.
- **Round 4** — climbable teeter lip (EDGE!/SCRAPE!/clutch save), SCORE ATTACK
  mode with lives + respawn, score/combo/KO points and bests, four tellable toys.
- **Round 3** — beach ball, launch pads, real ballistic Y, SHIELD/NITRO/GOO
  crates, cup 5 MAYHEM PIER, sudden death, KO tally, AI edge-braking rewrite.
- **Round 2** — full art pass: sky/sea/clouds, ink outlines, googly eyes, printed
  floor with a live danger stripe, key/fill/rim lighting, sticker HUD, pop-up
  avoidance, bloom + grade, measured `fitDistance()` camera.
- **Round 1** — camera fitted to the action; sea/crowd/toys; drift, pause, camera
  toggle, clutch save; AI targeting rewrite; cups with stars, unlocks and a save.
- **Original build** — arcade car physics with grip/drift/mass/impulse collisions
  and an aggressor bonus, three AI personalities, power-ups, hazards, a shrinking
  crumbling arena with instanced debris, comic BONK pop-ups, Web Audio only.
