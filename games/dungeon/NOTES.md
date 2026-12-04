# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash in a wide arc, Shift/RMB dash-roll with i-frames. Clear the room -> portal opens at the arch ->
ride it down. 8 hand-built depths (slime -> bat -> skeleton -> archer -> Slime King -> charging knight
-> swarm -> Stone Golem) then Endless Depths. Stars: 0 hits=3, <=2 hits=2. Physical gold coins with a
magnet, time bonus, localStorage stars/gold, level select with locks + code-drawn enemy icons, `#all`.

**Why different**: melee combat with a 3/4 follow camera, lit like a real crypt (amber torch pools in
cold moonlit stone), not a grey tech-demo diorama.

## Earlier rounds (summary)
- R0: whole skeleton (menu/select/play/win/lose), 7 enemy AIs, pooled VFX, WebAudio, endless mode,
  debug hooks. Lessons: near wall must stay low; attack on mousedown; RoomEnvironment ~0.13; boss
  handle set at spawn; verify <0.3s effects with a forced long-lived debug version.
- R1: rewrote the floor/wall stone texture (+fake AO), rebuilt the camera (whole room in frame),
  tapered sword-trail shader, readable bosses, fair spawn grace, ground telegraph rings for every
  wind-up, pause/blur handling, hero ring + glow + run cycle, level-select cards with icons,
  combo counter, physical coin drops, per-level disposal.

## Round 2 — art direction pass. The 10 worst things and what I did
Shot 10+ screens (menu, select, depths 1/2/3/5/6/8, win, lose, pause) and judged them harshly.
1. **The whole game was grey-brown mud.** Torches emitted no visible light; the floor was one flat
   value everywhere. -> New lighting rig: cold moonlit hemisphere + cool key/fill/rim, and two real
   warm point lights on the floor braziers with flicker. Every brazier and crystal now also paints an
   additive `pool()` of light on the floor, and the hero carries his own warm pool. The room finally
   has warm pools inside cold shadow.
2. **No colour grade at all.** -> Added a `ShaderPass` (cold teal shadows / warm amber highlights /
   saturation / grain / vignette) + a shader-driven red edge pulse on hurt. **Lesson (important):
   it must go BEFORE the bloom pass** — as the last pass it rendered the frame ~50% too dark, because
   a trailing custom pass does not get the composer's output conversion.
3. **The hero was an unreadable toy** (blue cone, grey stick, tiny). -> Rebuilt him: 1.3x scale,
   tapered cuirass, gilded bands, pauldrons, crimson cloak, helm with visor slit + crest, round
   shield with a boss, and a proper longsword (tapered blade, gilded crossguard, glowing fuller).
   Legs now swing in the run cycle; dash squash uses his new scale.
4. **Enemies were emoji.** Slimes were flat green balls, skeletons/knights were chess pawns. ->
   Slimes are now gel: dark inner core + translucent shiny skin + wet specular glint + sclera/eyes.
   Skeletons got a rib cage and pelvis, everyone got glowing eye pinpoints, knights a cape and belt,
   archers a quiver, bats ears.
5. **Nothing was grounded** — every model floated. -> A shared soft `contactShadow()` disc under the
   hero and every enemy type (the bat's stays pinned to the floor as it flies).
6. **Torches were flat yellow paper cones** stuck on the wall. -> Real braziers: iron bowl, glowing
   coals, a 3-layer additive flame that flickers and spins, and embers that drift up from every fire.
7. **The rooms had zero architecture** — four flat boxes. -> Plinths, cornices, pilasters on all three
   walls, an arched doorway at the portal spot, crimson banners with gilded sigils, foreground corner
   columns that frame the shot, and a big teal sigil worked into the middle of the floor.
8. **Blown-out white blobs.** The rune telegraph rings, the sword trail and any telegraphing boss all
   clipped to white under bloom. -> Dimmer rune texture, telegraph tint capped at 0.45 emissive
   intensity (hit flash gets 1.5), trail opacity 0.85->0.6 and a bluer colour, bloom 0.46/0.7/0.85.
9. **The aim indicator was a grey debug smudge**, and the hero ring looked like a debug circle. ->
   The wedge is now a gilded slash-arc footprint that brightens only when the swing connects; the hero
   marker is a slowly rotating gilded rune ring over his light pool.
10. **HUD and menus were placeholder.** -> HUD is carved-stone plaques with gilded edges and corner
    rivets; the depth label is a plaque; the objective bar is amber; the dash meter is bigger and
    glows when ready; the chain counter is a flame gradient. Panels/cards/level-select moved from
    purple to warm stone+gold. The menu overlay was 30% transparent and the camera closer, so the
    crypt diorama is finally visible. Locked cards were unreadable — brightness/opacity raised.
    Also: floor texture got a derived **bump map** (slabs now catch the raking torch light), smaller
    slabs, chipped corners, and the particle point size was cut from 110 to 62 (they were bokeh balls).

## What is still weak (honest, for round 3)
- **Depth 8's Golem still reads as a grey rock heap** from this camera; its silhouette needs a taller,
  more angular shape and the eyes are its only read.
- **Balance is still guesswork** (carried over): the horde can pin you, 5 hearts may be too few at
  depth 7+, no heal source other than the 9% heart drop.
- **Every depth still looks like the same crypt.** The props are shared; no per-depth biome (ice,
  bone, lava, library...), no per-depth palette shift.
- **The centre of the room is still fairly empty** — the floor sigil helps but a boss room wants a set
  piece (a throne, a broken statue, a pit).
- **No sound design pass**: no ambient crypt drone, no music, and every sfx is untested by ear.
- **Frame times are unverifiable headless** (53-60ms even with bloom+shadows off); real-GPU perf is
  assumed but unproven. More point lights + bump maps may cost something.
- The hero's **head still reads as a pale ball with a gold band** from directly above; the crest is
  too small to silhouette.
- Camera can still show the outer shell when hugging a side wall; no occlusion fade on pillars.
- No touch/gamepad controls; no pause on tab-hide (only window blur); endless has no record screen.
