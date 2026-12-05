## Round 23 (this round) — focus: NEW CONTENT (the sky) + HUD/layout surgery

### Older rounds in one paragraph (read git history for detail)
R1-R12 built the loop (fly, soak blazes, save three towers) and the economy (tank, tender, combo,
overdrive, bucket drop). R13-R17 fought the camera and the fire lighting: the chase cam is now
33 m back with an aim point that leads the velocity and leans to the objective, and the fire light
pool went from a 62 m orange floodlight to a physical 26 m source. R18 added the igniter DRONE and
the HAZMAT chem plant; R19 fixed the drone arrival cone and gave it a searchlight. R20-R22 were an
art-direction campaign: the "tan city" turned out to be the split-tone grade plus CLOSED additive
fire shells (R22 opened them), fog went 190->52 m, contact shadows and a heli skin were added, and
the HUD panels/markers were rebuilt.

### The 10 worst problems I could see in my own shot.mjs screenshots
1. **THE SKY WAS EMPTY.** Twenty-two rounds and the top half of every frame was a bare gradient.
   Nothing in this game ever happened above the rooftops, so there was no escalation and no reason
   to look up. This was the content hole the round had to fill.
2. **The mission-select screen did not fit 720p.** 22 cards at 144 px made four rows and pushed
   the livery bar AND the Back button clean off the bottom — you could not get back to the menu.
3. **Markers were DELETED, not clamped, below the horizon.** `if(syp > H-150) continue;` sits
   AFTER the edge clamp (which caps at 597 px), so any objective under the frame simply vanished
   from the HUD instead of being pinned to the edge.
4. **Markers landed on top of the HUD furniture** — the 78 px side margin put every left-hand
   marker on the flight-brief card and the tac map, every right-hand one on the buildings panel.
5. **The score panel is still a big empty box dead centre** of the frame for the first ten seconds
   of every mission (sixth round running).
6. **Fires read as campfires on a roof** — no facade burn from cruise altitude, no plume, so "the
   city is burning" is carried entirely by HUD text.
7. **The water jet is still a straight white column** with no impact burst (eighth round).
8. **The helicopter is a 60 px sprite** at the default 33 m chase distance.
9. **The `dusk`/`firestorm` skies are a flat magenta wash** — the horizon band bleeds up through
   the fog and paints the whole lower frame pink, so every warm mission looks identical.
10. **Nothing in the game had a deadline.** Every objective is a list; the only clock is the
    mission timer, so there is no "oh no" moment inside a mission.

### What I changed
- **NEW CONTENT — THE BURNING AIRSHIP** (~330 lines: `buildAirshipProto` / `spawnAirship` /
  `updateAirships` / `airshipSaved` / `airshipCrash` / `dropBomb` / `bombImpact`). A 21 m zeppelin
  — ribbed doped-fabric envelope with a red livery band, cruciform tail fins, a lit gondola, two
  nacelles with spinning prop discs, a glowing fire blister aft and a strobe — enters from a random
  bearing and drifts across the city on the wind. It **sinks as it burns** (buoyancy loss across
  its life, plus more sink per HP lost), sheds flames/embers/smoke on the wind, and every ~7 s
  **drops an incendiary bomb** (pooled mesh, ballistic, impact FX) that lights the nearest tower or
  a street wreck. It has a hard **countdown**; douse the envelope (get above it within 25 m and
  hold F — mist falls onto the fabric, splash + steam + a soak bar on the marker) and the crew limp
  it away for **+900 and the AIRSHIP SAVED bonus**; let the clock run out and it **comes down**:
  three towers ignite at once, hull -2, a 46 m shockwave and a fireball.
- **Two new missions** (now 22 + endless = 23 cards): **21 Air Alert** (one airship, dusk) and
  **22 Zeppelin Fall** (two airships in the rain with drones and ember storms). Wired into the
  card tags, mechanic chips, live HUD chip and bonus list.
- **Endless escalates into it** — from wave 6 the Night Siege sends airships as well.
- **Airship framing assist in the camera**: within 56 m the camera pulls back 11 m and the frame
  drops halfway to the envelope. A 21 m target 12 m BELOW a 33 m chase cam does not fit in shot —
  the first build of this feature was invisible in every single test screenshot.
- **New marker class `.mk.air`** — a wide envelope lozenge with an amber countdown and a soak bar,
  ranked ABOVE every other objective and exempt from the "don't marker the helicopter" rule.
- **Marker safe box now dodges the HUD**, and the delete-below-horizon bug is fixed.
- **Mission select fits 720p**: 8 cards per row (`box-sizing:border-box` was the missing 12 px),
  tighter type, livery bar and Back button both on screen.
- Test hooks for the next round: `airship()`, `soakAirship(hp)`, `airLife(s)`, `st().air`.

### Verified this round (screenshots, not guesses)
Title -> select (fits, Back reachable) -> mission 1 unchanged and still winnable (CITY SAVED, 3
stars) -> mission 21: airship spawns, marker + chip + countdown, soak bar drains, AIRSHIP SAVED
bonus ticks green with +900 and an overdrive charge -> forced crash: 10 fires became 13 and the
airframe went 3 -> 1 -> mission 22 flown 20 s in rain/storm with an airship, bombs and drones live.
**Zero console errors on every run.**

### Still weak (start the next round here)
- **THE AIRSHIP IS THE WEAKEST-PRESENTED THING I SHIPPED.** It works and the numbers work, but
  in-frame it is a pale blob at the bottom edge behind the water bar. The envelope albedo is still
  too bright for the dusk grade, the fire blister is a sphere that reads as a lump rather than
  fire, and there is no arrival beat. Next round: a banner + camera beat when it enters, a darker
  skin, and real flame geometry on the aft third instead of particles alone.
- **The bomb drops are almost never seen** — they fall from a low altitude into a city already
  full of fire. Telegraph with a ground decal and a whistle.
- **The score panel is still an empty box** (problem 5, untouched this round).
- **The water jet is still the weakest thing on screen** (problem 7, eighth round).
- **The `dusk`/`firestorm` magenta wash** (problem 9) is untouched.
- **Missions 2-20 have still never been flown by a human**, and the two new missions are tuned on
  paper only: a 48-56 s airship clock inside a 210-225 s mission has never been played end to end.
- **No music, no heat shimmer**, and the lose screen still hides the city.

---

## Round 22 — focus: VISUAL QUALITY & ART DIRECTION

### The 10 worst problems, all seen in my own shot.mjs screenshots
1. **THE TAN ROOF — six rounds of "the city is beige" and nobody found the cause.** Every
   albedo change (R20, R21) failed. The real culprit is in `addFire`: the burning-tower shells
   (`burn` additive orange, `soot` dark) are CLOSED boxes whose **top cap sits exactly at roof
   height**. The camera is always above the roof, so you were looking straight at an additive
   orange plate + a dark scorch plate painted over the burning rooftop. No albedo change could
   ever remove it.
2. **The fire light was a 62 m orange floodlight.** `PointLight(0xff6a1e, 40..300, 62, 1.25)` —
   soft decay over 62 m washed every neighbouring roof in flat orange. Second cause of #1.
3. **The street albedo was 0xd2ccc2 — near-WHITE tarmac.** With a cool street emissive on top it
   rendered as a bright mauve wash filling the bottom half of every frame, BRIGHTER than the
   roofs. The floor tier was the highest-value thing on screen.
4. **Aerial perspective was switched off.** Fog started at 190 m but the play area is ~150 m and
   the camera sits 33 m back, so every tower rendered at full contrast and the skyline was a flat
   cut-out pasted on the sky.
5. **No contact shadows anywhere.** Every tower was pasted onto a flat floor with zero AO, so the
   city read as cardboard cut-outs standing on a plane.
6. **The main rotor was invisible in every single screenshot** — four 0.30 m near-black strips over
   a lit roof are two pixels wide and gone. The airframe read as a floating red blob.
7. **The helicopter had no relationship with the ground.** No contact shadow, no downwash, nothing
   under the skids. It floated like a sprite.
8. **The score panel was a 196x66 EMPTY RECTANGLE** for the first ten seconds of every mission,
   dead centre of the frame — the most "debug box" thing on screen. The combo fuse inside it was
   `opacity:0` when idle, so the panel had no internal structure at all.
9. **Objective markers were bare 16 px diamonds with unbacked floating text** — debug waypoints,
   not a targeting system. Nothing tied the label to the target.
10. **The airframe was flat colour on a smooth sphere** — no panel lines, no rivets, no hatches,
    no wear — plus a near-white cream belly that read as a painted-on swoosh.

### What I changed
- **OPEN-BOX burning shells** (`burnGeo` now drops the +y/-y caps from the index buffer). This
  single change is the biggest art-direction win in the game's history: the burning rooftop went
  from a flat tan plate to a dark roof with the fire lighting it.
- **Fire light pool re-physicalised**: range 62 -> 26 m, decay 1.25 -> 2.0, intensity 40+260h ->
  26+150h, colour 0xff6a1e -> 0xff7a2e. The fire is now a light SOURCE with falloff, not paint.
- **THE TAN FIX in the grade.** The split-tone ramp ran `smoothstep(0.10,0.78,l)` at
  `hi=vec3(1.10,0.99,0.86)` — i.e. EVERY mid-tone in the city got +10% red / -14% blue. That is
  why six rounds of albedo work never stuck: the grade repainted it all tan. Now
  `smoothstep(0.26,0.92,l)`, `hi=vec3(1.055,0.995,0.925)`, warm 0.72 -> 0.60, sat 1.22 -> 1.14.
  Only real highlights (fire, lit windows, sunlit concrete) go amber now.
- **Key light desaturated**: `lerp(0xffeede, 0.52 -> 0.66)`, intensity `si*2.55 -> si*2.30`. The
  scene colour now comes from the sky and the cool fills, not from painting everything orange.
- **Fog 190/690 -> 52/430** (and the smoke-bank fog sweep retuned to match). Real depth: near
  towers crisp, far towers sinking into the sky colour.
- **Street albedo 0xd2ccc2 -> 0x8b8781**, pavement 0x8f8b84 -> 0x6e6a64, all six LOT tones and all
  six ROOF_TONES now cool dark grey (every warm tone removed) with the kerb band lifted back to
  0x7c7871 so the street grid still reads.
- **Contact shadows**: a new instanced AO blob under every tower (`aoTex`, one InstancedMesh).
- **Rotor reads**: blades 0.30 -> 0.46 m chord in mid grey with a bright leading edge and cream
  tip bands; the rotor disc is now TWO layers (faint additive sheen + a dark blade-strike ring at
  normal blending) and both counter-rotate.
- **Heli ground contact**: a dark pool that sharpens as you descend, plus a **rotor downwash dust
  ring** off any roof within ~22 m. **Airframe skin**: procedural `heliSkinTex()` (panel seams,
  rivets, hatches, soot aft of the exhausts). **Roof structure**: recessed deck inside a walkway
  border with a faded access line, so a roof is never a blank plate.
- **HUD**: score panel tightened to one baseline, mission panel 25% shorter, and all seven marker
  variants rebuilt as bracketed reticles with a dark pill label. **Fire ground glow** shrunk to a
  tight 2.0-4.2 m core pool — the last of the "orange saucer".

Verified: title -> select -> mission 1 -> warp onto a blaze -> soak reticle -> CITY SAVED panel.
Zero console errors. (Its "still weak" list is superseded by round 23's above.)
