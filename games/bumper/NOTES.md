# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(three r187 + RoomEnvironment / RoundedBoxGeometry / post-processing).

## Round 8 — NEW CONTENT: a fifth toy, two new hazards, a new crate, a new cup

Briefed as **add real content; everything old must keep working.** I shot the menu,
play on cup 1, Gale Dock rounds 3 and 5, the fans charging and blowing, a SLAM crate,
a weak plank opening, KOs, the round-end and score attack with five cars, and looked
at every PNG like a harsh reviewer.

**The 10 problems I set out to fix, and what I did**

1. **The game only ever had four toys.** Built a fifth car, **MOJO** (hot pink, a
   striped cattle paddle on the front and a bull-horn on the roof) with a brand new
   AI brain. Cars are now built from `ROLES.length`, `NCARS` is per-cup, and
   `resetCars` / the idle-station ring / the HUD cards all size themselves to it, so
   4-car and 5-car rounds coexist.
2. **Every AI had one tactic** (line up centre-side, shove radially outward). Added a
   **HERDER** brain: it picks the worst thing near its target — a charging windmill,
   an open hole, the oil — lines up on the *opposite* side and shoves them at it, and
   it stays clear of the hazard it is aiming at. Different approach lanes, real
   pressure from a different direction.
3. **The hazard list topped out at five and the floor never changed during a round.**
   New hazard tier 6 and two new hazard types (below); the chips list is driven by the
   same tier number as everything else.
4. **GUST FANS (new).** Toy windmills on the rim: a striped nozzle pointing to sea and
   a **horizontal pinwheel rotor** (a fan facing outward is edge-on from the play
   camera and reads as clutter — the windmill reads instantly). Cycle: idle → **charge**
   (blades spin up, lamp goes amber→red, a painted arrow and a soft streak cone appear
   on the floor, a beep) → **blow** (a real cone force that shoves cars and the beach
   ball outward, wind puffs, whoosh, camera shake). All AI now reads the cone and steps
   out of the lane. Two fans per round.
5. **WEAK PLANKS (new).** Printed hazard-bordered panels on the floor. Drive over one
   and it **shakes, then drops out and leaves a hole**: anything on it is swallowed
   (debris, crumble sound, slow-mo if it's you, `CRACKED THROUGH!`), and after 6.5 s a
   spare plank is slammed back down (`PATCHED!`). Springs and launch-pad air time fly
   over it; the AI refuses to drive into it; a SLAM blast cracks every plank in range.
   The map now changes *while* you fight.
6. **No reactive item.** Added the **SLAM crate (P)**: an instant shockwave that hurls
   every car within 7.4 units, pops the beach ball, cracks nearby planks, and scores
   per car hit. It is the "get them off the lip right now" button, not another stat.
7. **Six cups of the same disc.** New cup 6 **GALE DOCK** — five toys, gust fans from
   round 3, weak planks in round 5, and the launch pads come off at tier 6 because the
   floor was turning into a junk drawer.
8. **The menu no longer fit the screen** once it had six cups and five toys: the title
   was falling off the top of a 720px window. The left sheet is compacted throughout
   (smaller keys/modes/cups/roster, 3-column roster, capped height) and fits again.
9. **The hazard chip row collided with the boost gauge** at seven chips ("...NNING"
   clipped behind the SHIFT/DRIFT sticker). The list is now a tidy column down the
   right-hand side under the star counter.
10. **Debug junk on the menu.** A `nudge`/`thump` pop-up from the attract-mode pile-ups
    was firing over the menu sheet; those are now gated to non-menu states. Also added
    QA hooks (`__game.pow(t)`, `.crack()`, `.fan()`) because there was no way to test
    the new systems headlessly.

Re-tested clean: **no console errors and 60 fps** on menu, cup 1 play/drive/boost,
Gale Dock rounds 3 and 5, fans charging/blowing, SLAM, planks, KOs, round end and
score attack with five cars.

## Still weak (honest list for round 9)

- **The fans are not tuned by measurement.** The blow force is a guess (30 units/s²
  over 1.15 s); on Gale Dock round 5 the AIs die very fast, which suggests the cone is
  too strong or the AI dodge too weak. Nobody has watched a full 5-car round end to end.
- **The round-5 floor is a junk drawer anyway** — bar + posts + ball + oil + 2 fans +
  2 planks on a 7.8-radius disc. It reads as clutter from the play camera. Some of the
  old hazards should be switched OFF when the new ones arrive, not just the pads.
- **The wind cone still reads a bit like a grey smear** where it crosses the sea, and
  it is nearly the same colour as the oil slick where they overlap.
- **The weak planks' "cracking" tell is weak**: only a wobble and a yellow rim. A
  growing crack pattern or a countdown ring would be much more readable.
- **No new mode.** Score attack and brawl are still the only two; there is no
  round type that uses the new hazards as the *goal* (e.g. a shrinking safe zone).
- **The camera framing is still not cinematic** (round 7 complaint, untouched): the
  lean throws the arena off-centre and the sky/horizon is never in shot.
- **The `#end`/`#lose` QA hashes still fake the KO counters**, and the combo chip can
  still be on screen during the round-end pause.
- **Power-up crates are still plain white boxes with a letter** (round 7 complaint).
- **No music bed**, no gamepad/touch input, no difficulty options.
- **Balance of the 5th car is unmeasured**: MOJO is worth ~25% more chaos, which may
  make Gale Dock rounds far too short (15-20 s observed in one test).

## Older rounds (summary)

- **Round 7** — art direction pass: two-value toy cars (team-coloured ring, ivory
  body, cream helmet brim), printed playmat with sunburst + teal guide rings, rebuilt
  battle decals and lip, deeper sea with three foam rings, key/rim lighting, bloom
  threshold fixed for the linear-HDR pipeline, keycap HUD, banner moved off the
  round-win cards, menu dead keys fixed.
- **Round 6** — camera fit-everything solver (separate X/Y goals, ±0.34 R lean),
  cars 12% bigger and every cup ~10% smaller floor, slower top speed, 1.15 s teeter
  window + slow-mo dip + climb-back hint, battle decal layer under the danger stripe,
  conic speed-streak overlay, softer hit flash, AI idle bubbles.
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
