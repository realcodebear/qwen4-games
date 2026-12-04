# Harvest Day - round notes

Round 1 (kept): start screen, fence rails, collisions, mud pond, wheat canopy
rebuild, grain economy, barn guidance (ring/beam/arrow), minimap, day timer +
ranks, driving feel (roll/bob/brake/mud), audio, camera re-tune. Original file:
`scratch/harvest_old.html`; round-1 file: `scratch/harvest_r1.html`.

## Round 2 (this round) - focus: visual quality & art direction
Playtested with shot.mjs (start, driving, every camera, sunset, barn unload,
game over, restart loop, 50 s auto-drive endurance). Zero console errors, 60 fps.

### The 10 worst problems found this round
1. **Wheat looked like dark cheese/pinecone cubes** - head instances were far
   too dark (L 0.33), randomly rotated +-0.5 rad and sat in dark gaps, so the
   field read as brown popcorn instead of golden wheat.
2. **The follow camera still hid the header** (round-1's biggest weakness).
   Ray-traced the occlusion: the tall cab/body blocks any behind-and-below
   camera; only a steep 3/4 view plus a taller header silhouette can show it.
3. **Cut stubble read as a paved road / linoleum tiles** - full-size square
   cells, uniform pale colour, hard grid seams.
4. **No post-processing or tone mapping** - flat washed-out lighting, no glow
   on beacon/sunset, nothing to lift the art direction.
5. **Bland sky & invisible clouds** - clouds sat at y 96-132 (invisible from
   the ground; thin grey slabs edge-on); no horizon composition at all.
6. **Sunset was a muddy orange wash** - fog near/far swallowed the whole scene,
   hemisphere light too dark; no drama, no long shadows worth seeing.
7. **Empty world outside the fence** - flat green plane with dark speck "ticks",
   identical box trees, empty farm yard, no horizon.
8. **Combine was plain** - flat single-colour boxes, auger rested sticking out
   the back like a broken tail, no lights/stripes; barn was cardboard (flat
   roof colour, black-hole doorway, boxy silo).
9. **HUD/cards looked dated** - no blur, plain bars, minimap cut cells were
   near-black holes, no daylight indicator, title/end cards plain.
10. **Camera could be blocked by the barn** - cinematic/follow orbit put the
    camera inside/behind the barn roof (half the screen went black).

### What changed
- **Renderer**: ACES filmic tone mapping + exposure per sky preset, MSAA
  (samples:4) HalfFloat composer target, EffectComposer + UnrealBloomPass
  (0.3 day / 0.55 sunset) + OutputPass. Resize handled.
- **Wheat rebuilt**: wider stalks (1.12) and wide overlapping sheaf heads
  (2.42/1.8/0.9), bright golden palette (head L 0.44-0.67, warm emissive
  tint), rotation down to +-0.14, per-plant position/scale/height jitter so
  the grid disappears, two-frequency patch colouring.
- **Stubble**: low (0.13-0.22), narrow-ish warm straw colour with per-cell
  jitter - reads as cut straw, not paving.
- **Follow camera**: steep 3/4 shoulder chase (y 25.5, d 15, side 7) + the
  header was made taller (reel raised to y 2.5, taller red shield + yellow
  trim stripe). The red header, spinning reel and swath are now clearly
  visible while cutting. Cab glass more transparent.
- **Sight-line camera guard**: `clearSight()` lifts the camera above any
  building between it and the machine (fixes barn-blocked cinematic/follow).
- **Skies**: day got a warmer sun disc + horizon glow band (shader `uGlow`);
  sunset retuned (indigo zenith, hot orange horizon, low warm sun for long
  shadows, fog pushed to 330-1050 so the field stays crisp). Headlights glow
  at sunset. Fog far raised so the mountain ring reads.
- **World**: canvas-texture grass (noise + blade flecks), tilled soil bed with
  furrow rows, rutted dirt path, wood-plank texture for barn/fence/silo.
  46 instanced mountains on the horizon, 16 stacked-puff cumulus clouds
  (y 66-100, kept out of the play columns), trees get per-tree hue jitter and
  every 3rd is a pine, brighter tufts + 220 wildflowers, animated ripple
  pond, windmill with spinning blades, round banded silo with dome, plank
  barn doors, crates + water tank in the yard (all with collisions).
- **HUD/CSS**: glassmorphism panels (blur + gold borders), glossy bars,
  daylight drain bar, gold "on" buttons, dashed-border cards with backdrop
  blur, warmer minimap palette (cut cells are straw now, unload pad marked).
- **UX**: "Play again"/R now return to the start screen; P on the menu starts
  auto drive directly.

### Still weak (start the next round here)
- **Auto drive is still slow** (~12 cells/s vs 25 manual, round-1 issue):
  rows 6.2 apart vs 7.8 header re-cut overlaps, slow U-turns. Needs a proper
  serpentine with rounded ends + lookahead. Pure gameplay, untouched this round.
- 100% harvest inside 7:00 remains very hard for a human; scoring on tonnes
  or a longer day is still open.
- The wheat is still per-cell boxes: from very low angles the "tile" rhythm
  shows. A cross-plane or shader-based canopy would fix it but costs perf.
- Sunset grass outside the fence goes dark olive; a dedicated dusk ground
  tint (or warmer hemi ground colour) would help.
- No ambient occlusion / contact shadows; machines and trees sit slightly
  "floaty" on the ground at some angles.
- Sound mix is still unverifiable headless.
- `window.__h` debug hook (fillTank/teleport/endGame/setCam...) is still in
  the file - handy for the harness, remove if it bothers anyone.
- The unload pad ring is quite large/pale; could be tightened and made to
  pulse with bloom.
