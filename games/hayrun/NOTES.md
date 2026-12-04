# Hay Run - round notes

## Earlier rounds (summary)
**Round 1 - bugs, controls, camera, game feel.** Added the start screen, an analog steering wheel,
a stable suspension integrator, solid colliders with a spatial hash, a proper chase camera, the
delivery sequence with stars, engine/rumble audio, particles, milestone posts and a first HUD.

## Round 2 - focus: art direction (lighting, materials, colour, HUD)

### The 10 worst problems found by playing (screenshots of every control + warp to the river,
### the barn and the end card)
1. **The camera ended up inside tree canopies** - a green box filled half the screen for whole
   seconds. The old push-out only knew the trunk radius, not the canopy.
2. **Framing was wrong**: the load filled the bottom third, the tractor hid behind the bales, the
   trailer was cut off by the bottom edge and the road ahead was blocked by the stack.
3. **The world stopped at a hard flat horizon**: the ground plane ended in a pale seam, the sky was
   a flat blue gradient and the clouds were white paper slabs.
4. **Everything was lit flat** (hemi 0.78 + one sun, no tone mapping, no post): washed out,
   "default three.js demo", shadows like flat black cut-outs.
5. **Grass read as debris**: thin green sticks and grey pebbles scattered over the field, some
   clearly floating in mid air.
6. **Props floated or sank**: the ground is a 10 m grid but every prop was placed with the raw
   height function, so bushes, tufts and stones hovered up to a metre above the rendered mesh.
7. **The road was a flat brown ribbon**: no texture, no ruts, a hard straight edge into the grass,
   faint dashes for ruts, grey stones sitting on the verge like litter.
8. **The materials were all matte single-colour Lambert**: bales were yellow cardboard boxes, the
   tractor was a red slab, there was no specular anywhere, and the barn (the goal!) was an orange
   box with a floating roof.
9. **HUD looked like a debug overlay**: muddy brown glass, unreadable 3 px ticks, a plain grey
   progress line, a giant grey hint pill that wrapped to two lines.
10. **The start screen was a drab brown rectangle** over a badly framed live scene (rig cut off at
    the bottom-left, tractor hidden behind the panel).

### What changed
**Colour pipeline / lighting / post**
- ACES filmic tone mapping + exposure, sRGB output, and an EffectComposer chain:
  RenderPass -> subtle UnrealBloom -> custom grade pass (saturation, warm highs, vignette)
  -> OutputPass. Tone mapping is applied once, in the OutputPass.
- Sun 2.9 warm + hemisphere sky/ground bounce + a cool fill from the opposite side; shadows
  tightened to a 42 m box. PMREM environment (RoomEnvironment) is assigned only to the shiny
  materials (chrome, glass, hub caps, paint) so nothing else gets a grey wash.
- Palette re-balanced twice by eye: the first attempt was too dark/murky, the second too pale.

**Sky, horizon and weather**
- New sky shader: horizon haze band, sun disc that blooms, warm wide wash.
- Three distant hill rings (blue / hazy / green, higher-frequency ridges) that follow the camera,
  so the horizon is never a void and the fog reads as aerial perspective.
- Clouds rebuilt as instanced low-poly cumulus blobs with a blue underside instead of white slabs.

**Ground, road and vegetation**
- Ground is now a patchwork quilt (meadow / dry / stubble / plough / deep green) with fine
  variation, plus a wet-sand band along the river.
- New `groundH()` interpolates the *rendered* 10 m ground grid; every prop, the road samples,
  `surfaceAt`, the camera floor and falling bales now use it. No more floating bushes.
- Road: procedural dirt texture with wheel ruts, crown highlight and gravel, plus a fading grassy
  shoulder strip. Stones are now set into the road edge instead of littering the verge.
- Grass: crossed-quads with an alpha-tested blade canvas, wind sway injected into the vertex
  shader, placed in banks along the verge (and as reeds on the river banks). Rendered with a
  flat-lit basic material on purpose - lit crossed quads went black half the time.
- Trees: pine / round / layered-block shapes in three green families, planted in copses and
  hedgerows instead of an even scatter; each tree registers a **canopy volume**.
- Flowers, milestone posts, hedges around the fields, round bales lying in the fields.

**Camera**
- Boom now tests six boom-length x elevation candidates against the canopy volumes and cranes up
  over the foliage instead of only pulling in (pulling in just left you staring at a trunk).
  `camUnstick` walks it back if it still intersects, plus the old trunk push-out and ground floor.
- Higher 3/4 framing (18.4 back, 7.5 up, look point between tractor and trailer) so the whole rig,
  the load and the road ahead are readable at once; the foliage test keeps a 2.4 m margin so no
  canopy edge sits in the corner of the frame.
- Off-road load rumble softened (4.6 -> 2.7): a corner or a bump no longer empties the trailer
  the instant the wheels leave the dirt.

**Models and materials**
- Bales are round: cylinder with a straw side texture, concentric-cap texture and twine rings.
- Tractor: grille bars, chrome headlight rims, exhaust with a chrome cap, curved rear fenders,
  running boards, tail lights, roof vent, steering wheel, treaded tyres with hub caps.
- Trailer: plank deck, stake sides, mudguards, tail lights, number plate.
- Barn rebuilt: gable roof with boards, ridge cap, weathervane, cross-braced doors, white trim,
  side windows, warm loft window and lamp, better silo, a yard bale stack and a real sign.
- Particles are now billboard puffs from a radial canvas texture (bigger off-road plumes).

**HUD / screens**
- Wood-and-brass styling everywhere. Load panel with real bale icons, a new **GRIP** bar
  (lateral force vs static grip - the load now warns you before it slips), distance.
- Painted dial gauge: cream face, ticks with numbers, red zone, needle, grip arc, gear window.
- Route bar in wood with landmark marks; key chips replaced the wrapping hint pill.
- Start screen: three-quarter camera framing the rig in the left third, wood-grain panel,
  clearer key legend and a line that mentions the grip bar. Result card shows the bale row.

### Still weak (start the next round here)
- **The countryside is still one long green ribbon.** The patchwork only reads from a distance;
  up close the field is a big flat green sheet. It needs hedges crossing the view, more
  mid-distance landmarks (farmhouse, water tower, haystacks) and stronger shadow contrast.
- **The river crossing is the worst area**: a narrow flat blue slab, a wide sand band and a
  bridge that is just planks. No bump or splash when you cross it, and the water never moves.
- **Grass clumps are still "scattered marks"** rather than a meadow. They sit correctly now, but
  the density/size balance is not right and the field beyond the verge is bare.
- **No failure state and nothing to do but drive straight.** Still no time trial, no shortcuts,
  no mid-run consequence; you can deliver 0 bales and still get a card.
- **Bales still fall off too easily off-road** (the rumble term is strong) and they bunch up in
  the middle of the deck after a spill instead of settling back into rows.
- **Sound has never been heard** (headless): engine, thuds, chimes and the new creak-less load
  warning need a human listen.
- **Perf is unmeasured.** The composer + bloom, ~7k grass instances and the per-frame canopy tests
  should be fine but nobody has looked at a frame counter.
- Headless Chrome throttles rAF, so real speed/feel is faster than the screenshots suggest.
