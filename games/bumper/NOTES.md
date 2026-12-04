# Bumper Brawl — notes

Toy-plastic sumo with bumper cars. One self-contained file: `games/bumper/index.html`
(~2650 lines, three r187 + `RoomEnvironment` / `RoundedBoxGeometry` / `BufferGeometryUtils`
/ post-processing).

## Round 2 — art direction pass (this round)

Round 1 fixed the camera, the feel and the level structure. The picture was still a
prototype: a flat gradient backdrop, black doughnut cars on a pale plate, and a HUD made
of generic cream boxes. This round rewrote the whole visual layer.

**The 10 problems I set out to fix, and what I did**

1. **The background was a flat blue gradient with psychedelic radial bands** — no sky, no
   horizon, no depth. Rewrote the sky dome (three stops + a sun disc/halo along `SUN`) and
   the sea: one swell system in a rotated frame, a turquoise halo, a foam collar, and a
   dissolve into the sky colour so sea and dome share one seam. Two cloud families now:
   a low deck below the platform and a bank sitting on the horizon line.
2. **The cars read as black rubber doughnuts.** The bumper ring is now fat **cream** with a
   team-coloured top trim, the body is bigger and brighter, there are inverted-hull ink
   outlines on body/head/ring/eyes, googly eyes sit on the hood cowl tilted up so the high
   camera sees them, the head+cap+pom is taller, the antenna is taller with a glowing ball,
   and the wheels poke out under the ring for a real silhouette. A white hood chevron makes
   the heading readable from straight above.
3. **The floor was a washed-out cream plate with 150 pastel dots that read as dirt.** Now:
   16 sunburst panels, three bold guide rings with distance ticks, a printed rosette + star
   in the middle, soft tyre scuffs, a fine grain, a bowl-shaped vignette, and a **28-segment
   red/cream danger stripe drawn live at the crumbling lip** so the edge hazard is always
   visible however far the floor has gone.
4. **Lighting was flat and shadowless.** Real key/fill/rim trio: the key comes from up and
   behind so every car throws a long soft shadow *towards* the camera, plus a cool rim, a
   warm low kick, a low hemisphere and `NeutralToneMapping` at 0.92 exposure.
5. **The rim was a patchwork** of red/white skirt plus alternating blue/white curb dominoes
   at two heights. Now one clean continuous cream coping ring, and the danger lives on the
   floor instead.
6. **The frame edges were litter** — balloons on white slabs, a blue boat slab, beach balls.
   The crowd is now 10 pool-floaty rings with striped parasols at the back and two waving
   spectators each; the toys are fewer, bigger and further out; the sailboats live on the
   horizon. A soft dark pool on the water grounds the platform.
7. **The HUD was four identical cream cards.** Rebuilt as printed toy stickers: dot-print
   card texture, chunky ink outline, hard drop shadow, slight tilt, round face badges, a red
   ribbon round plaque, a star trophy chip, hazard chips moved to the bottom centre, boost
   gauge bottom-left with a bolt, power-up timers bottom-right.
8. **Pop-ups and banners piled on each other.** Pop-ups now avoid each other and stay out
   of the banner band; the banner moved up with a dark subtitle plate; the EDGE warning is
   a red chip at the bottom instead of text over the action.
9. **No image finish.** `EffectComposer` → `RenderPass` → subtle `UnrealBloomPass`
   (strength .16, threshold 1.35 — only the spark and the additive glows) → a grade pass
   (saturation, contrast, warm highlights / cool shadows, vignette, a `uFlash` that fires on
   big bonks and round wins) → `OutputPass`.
10. **The camera framing was wrong in both directions.** Replaced the closed-form distance
    with `fitDistance()`: it projects ten points on the lip and pulls the camera in/out
    until the ring fills 84% of the frame (66/80% on the menu, which slides the picture
    right of the sheet). The look target now catches up faster than the position, and the
    follow-lean after a car falls was cut from 0.60R to 0.30R — the old values threw the
    arena out of shot.

Also fixed on the way: the sail instance colour was tinting the sail red/blue (it is a
multiplied map); the cloud puffs were pure white blobs with no shading; splash droplets were
pure white and read as litter; the menu sheet is now a playset box with a stitched inner
border and a strip of tape; the win/lose score row is four sticker cards with the winner
highlighted.

## Still weak (honest list for round 3)

- **The sea is clean but quiet.** The swell amplitude fades out past ~90 units, so anything
  beyond the crowd rings is a flat blue field. It needs a second, much larger and slower
  graphic element (swell bands, a current, foam patches) that cannot alias.
- **The foam collar around the platform is barely visible.** It is mostly hidden by the
  platform's own skirt from a 40° camera; only the side lobes catch the eye.
- **Bloom is almost invisible.** Threshold 1.35 was needed to stop the floor glowing, so the
  sparks and the antenna barely bloom. A separate emissive-only layer or a brighter spark
  would let the glow read without washing the arena.
- **Shadows are soft but short**, so on the bright floor they still read as a dark blob
  rather than a cast shadow. A slightly lower sun angle would help — the sky glow position
  would have to move with it.
- **The power-up crates were never seen in a screenshot.** They may be spawning and being
  collected instantly; their art (a letter box) has not been reviewed at all this round.
- **Rounds still end too fast and too randomly** (carried over from round 1). No pacing pass
  has happened: a round is often over in 10-20 s and sometimes everybody goes in at once.
- **The player has no defence** — no block/brake/parry, so being lined up on by two cars is
  usually fatal. The clutch save only works over the lip.
- **Spectating is still boring** once you are out; the only escape is ENTER to fast-forward.
- **Sound is still untested by ear** — the engine drone and the crowd cheer in particular.
- **No touch/gamepad controls**, no rebinding, no music.
- **The spinning bar collision is still a 2D segment test**, so height is ignored.
- **Only 3 power-ups**, no negative pickups, and crates still fall through crumbling tiles.
- **Cars are better but still similar to each other** — the four personalities are only
  legible from the name plate, not from the model.

## Older rounds (summary)

- **Round 1** — camera lowered and fitted to the action; sea/crowd/toys added; painted
  contact shadows and team ground rings; drift (Shift), pause, camera toggle, clutch save;
  AI targeting rewritten around "who is closest to the lip"; four cups with stars, unlocks
  and a save; KO toast, confetti, slow-mo and hit-stop; HUD compacted; bug fixes (skid
  quaternion, boat sail, `clearViewOffset` each frame, duplicated boost constant).
- **Original build** — arcade car physics with grip/drift/mass/impulse collisions and an
  aggressor bonus, three AI personalities, power-ups (big/magnet/springs), hazards (bouncy
  posts, spinning bar, oil), a shrinking crumbling arena with instanced debris, a canvas
  floor clipped and re-uploaded as the radius changes, hit-stop, screen shake, squash and
  stretch, comic BONK pop-ups, Web Audio only.
