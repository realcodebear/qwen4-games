# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(~2500 lines, three r187 + `RoomEnvironment` / `RoundedBoxGeometry` / `BufferGeometryUtils`).

## Round 1 (this round) — camera, controls, game feel, levels

The old build was "correct but dead": a 55° top-down camera 40 units out made the cars
30 px blobs on a plate of cereal, nothing in the world read as a place, and there was no
progression at all. Everything below is a rewrite of a whole system, not a tweak.

**1. Camera (biggest change).** Elevation 55° → 40°, distance `R*1.94` instead of `R*2.42+5`,
so the whole arena still fits but every car is ~2.5× bigger on screen. The frame leans 42%
towards the action (clamped to 26% of R so the near lip never leaves the shot), pulls in a
little when the cars bunch up, kicks the FOV on boost/speed, rolls slightly on big shakes,
and — new — **dips down after a car that goes over the lip** and follows it for ~1.9 s.
`C` toggles a close camera. The distance is solved from the FOV and the window aspect
(`max(vertical fit, horizontal fit)`), so the arena stays fully framed on narrow windows and
as the floor sinks. On the menu the frustum is offset so the arena sits on the right of the
sheet instead of hidden behind it (offset only above 1100 px wide). The spectator ring keeps a
minimum radius so it never follows a tiny late-round floor under the camera.

**2. World.** The sea shader was rewritten (two outward swells, crests, a foamy collar that
hugs the live arena radius, glitter, distance haze) and the fine detail is faded with distance
— that killed the horrible moiré starburst that appeared whenever the camera looked across
the water. Added 12 **balloon floats with bobbing spectators** ringing the arena (they jump
when `crowdCheer()` fires), plus beach balls, rubber ducks and sailboats on the water.

**3. Cars read.** Painted contact-shadow blob under every car (real shadows alone were
invisible), a team-coloured ground ring per car, a white ring + chevron for the player,
drift skid marks (correctly oriented quads), boost exhaust puffs, drift sparks.

**4. Controls / feel.** `Shift` = drift (grip 0.24, +42% steering, sparks, skid marks),
`P`/`Esc` = pause with Resume / Restart round / Cup select, `C` camera, `M` mute,
`R` restart, `Enter`/`Space` start from the menus. Steering now works at low speed so you
are never stuck facing the sea. Engine drone (saw+square through a lowpass) follows speed.
**Clutch save**: `Space` while you are falling (once per fall) hops you back onto the lip
with a green shockwave and a "SAVE!" pop — the single best "one more try" moment in the game.

**5. AI.** Targeting rewritten: it scores rivals by *closeness to the lip*, distance and
whether it is already on the centre side, then lines up on the inside and commits (aims past
them) instead of orbiting. Anti-stalemate: a `quiet` timer makes everyone impatient after 7 s
and toasts "nobody is falling"; a `ramp` keeps the AI from being maniacal in the first 4.5 s
of a round so the player is not shoved out before they touch a key.

**6. Levels + progression (was missing entirely).** Four cups (`PLAYSET / HARBOUR / STORM BAY /
TOYBOX PRO`) each a best-of-5 with its own radii, hazard schedule and AI aggression.
Stars per cup (1 = win, 2 = lose one round, 3 = 3-0 sweep), trophy shelf, cup unlocking,
`localStorage` save, `#all` in the URL unlocks everything. Level select lives on the start
screen; the win panel offers "next cup ▸".

**7. Juice.** Confetti instanced burst on every KO and on winning, floor shockwave rings on
boost and big bonks, foam rings on the water where cars land, KO toast ("ZIGGY knocked out
YOU"), card squash on hit, slow-mo + hit-stop when you personally splash, edge danger
vignette + "EDGE!" warning.

**8. HUD.** Compact cards (the old ones were huge and duplicated "YOU"), cup name, round
`n / 5` with pips, star counter, boost bar that glows green when ready and names its keys,
power-up timers, hazard chips.

**9. Rounds resolve.** Sinking floor is faster, `SINK_MIN` 3.4, `ENTER` fast-forwards the
floor when you are already out, and a simultaneous 4-car splash is now "MUTUAL DESTRUCTION"
instead of silently counting as a loss.

**10. Bug fixes.** Skid-mark quaternion was wrong (they drew as random scratches); the boat
sail was perpendicular to the hull; the crowd parasols hid the spectators; `clearViewOffset`
was being called every frame; the boost cooldown constant was duplicated in two places.

## Still weak (honest list for round 2)

- **Rounds can end too fast and too randomly.** The AI is good at shoving now, so a round is
  often over in 10-20 s and sometimes everybody goes in at once. Needs a difficulty/pacing
  pass: maybe a "last car standing" bonus, or AI that hesitates when it is already near the lip.
- **The player has no defence.** There is no block/brake/parry, so being lined up on by two
  cars is usually fatal. The clutch save only works over the lip.
- **Spectating is boring.** Once you are out you watch for up to 30 s. A "skip to result"
  button or a fast-forward would help.
- **Sound is still untested by ear.** The new engine drone and the crowd cheer in particular
  are set by eye against the node graph; the cheer may be hissy and the engine may buzz.
- **No touch / gamepad controls**, and no way to rebind.
- **The spinning bar collision is still a 2D segment test**, so height is ignored.
- **Power-ups are still only 3 kinds** and the crates fall straight through the floor tiles
  that crumble; no negative pickups.
- **No music**, just SFX + engine.
- **Cars still read as blobs at a glance** — the googly eyes only show at the close camera.
  Bigger heads or a clearer silhouette per character would fix it.
- **Confetti scraps can look like litter** sitting on the floor for a second before they fall.
- **No per-round objective variety** — every round is the same "be last" goal with hazards
  changed. A round with a twist (collect 3 crates, survive 20 s) would add variety.

## Older rounds (summary)

- Built the whole game: arcade car physics (forward/lateral split, grip vs drift, mass,
  momentum, impact spin), impulse car-vs-car collisions with an aggressor bonus and
  tangential friction, 3 AI personalities, power-ups (big / magnet / springs), hazards
  (bouncy barber-pole posts, spinning bar, oil slick), a shrinking crumbling arena with
  instanced debris, a canvas-drawn floor that is clipped and re-uploaded as the radius
  changes, hit-stop, screen shake, squash-and-stretch, comic BONK pop-ups, Web Audio only.
- Fixed on the way: the underside cylinders were scaled on the wrong axes (an 80-unit slab
  through the screen), the underside caps hid the floor texture, a `transparent` floor
  material covered the particles, point sprites did not rasterise at all in headless Chrome
  (particles rewritten as InstancedMesh), and the player used to spawn facing the edge.
