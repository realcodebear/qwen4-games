# Surf Rush — build notes

## What the game is
Chase-cam surfing on one long living wave. Carve the face (A/D), pump (W), stall/duck (S),
launch off the lip with Space for spins/flips/grabs, duck into barrels, collect golden shells,
thread RIBBON GATES, ride DOLPHINS out of the trough, skim hazards for CLOSE CALLS that fill
FEVER, ride SET WAVE windows for x2, **fight out of RIP CURRENTS** and grab the rare **PEARL**.
**13 beaches + an endless Score Attack**, 1-3 stars, boards + wetsuits unlock, PRO mode,
localStorage saves. `?all` / `#all` unlocks everything; `?lvl7` preselects, `?play` starts,
`?auto` autoplays (the shot tool can only pass a query string — the fragment never arrives).

## Rounds 1-11 (summary)
- **R1** killed the dead attract mode, rebuilt the chase rig, sets and lulls, fixed the dead Space
  launch, re-based scoring, magnetised shells, bigger wipeout, HUD rework.
- **R2** art direction: ripple normals, form shading, low side sun, procedural sand, softer swell.
- **R3** camera re-aimed over the lip; SET WAVES (x2); driftwood logs; Score Attack; beaches 8-9.
- **R4** CLOSE CALLS + FEVER; wave/curl rebuilt so the camera is never inside it; HUD contrast.
- **R5** palette + light rebuild, camera rider-relative, solid white lip, bloom tamed, foam churn.
- **R6** LOW BOARD CAM, sets that peel, sky/fog de-washed, water re-textured, night foam glow.
- **R7** ocean palette, streaming foam trail, waves raised, instanced 3-tone clouds, radial blur.
- **R8** RIBBON GATES, DOLPHINS, KELP, TRICK CHAIN, halo/spray/banner fixes.
- **R9** RUN SECTIONS (4-7 per ride, own multiplier + objective + banner), PRO mode, live HUD.
- **R10** content density; section envelopes drive the water; results panel stats.
- **R11** THREE-QUARTER SURF CAM, faceFpAt() fixed the camera height clamp, WH_SCALE 0.62 -> 1.0,
  the lip always throws, board and rider proportions, spray doubled, wipeout rig, opening arc.
- **R12** ART DIRECTION round: face palette rebuilt dark-then-light with a turquoise core, fog
  pushed to 900-2600 m and tinted with deep water, shells rebuilt as ribbed scallops with a water
  ripple ring, near-field noise re-streaked, foam as churn, wake ribbon rewritten (finally
  visible), four layered horizon landmasses + haze band, headland rebuilt, sea-glass HUD, dark
  plates behind score pops, night palette no longer uses day clouds.

## Round 13 (this round) — NEW CONTENT
### The 10 worst problems in the frames at the start of the round
1. **No new content.** 12 rounds of polish on the same four hazards; nothing new to learn after
   beach 6, so the ride flattens out.
2. **The menu could not be used.** With the level grid at 4 rows the panel ran off a 720 px
   screen: the title was cut and the RIDE button was unreachable at some window sizes.
3. **Debug switches did not work through the screenshot tool** (`#all` never arrived), so
   beaches 2-13 and every new mechanic could not be tested at all.
4. **Nothing in the frame told you what was coming** on the beaches with gates/dolphins/rips —
   the telegraph only knew about the six solid hazards.
5. **Section objective text could print `UNDEFINED`** for any objective type not in the noun map.
6. **`NEW BEST — BEAT 0`** printed on every first run.
7. **The results panel had no idea the new content existed** (no rip/pearl stats).
8. **Chips stayed lit over the results panel** after a run ended.
9. **The rip was invisible** — a sheet lying on the face is viewed almost edge-on in this camera,
   so it projected to a sliver and the hazard was undodgeable-by-surprise.
10. **Rip spawn never set `o.x`**, so the whole band sat at x=0 in open water, off the face.

### What I changed
- **RIP CURRENT (new hazard + new mechanic).** A band across the whole face, 26-46 m long. While
  you are inside it drags you down the wall, eats 55 %/s of your speed, lifts the close-out wall
  and tangles the board; you fight it by carving up (A). Get out the far side after 0.75 s for
  **ESCAPED THE RIP +700 x combo**, sit in it 2.9 s (or get dragged below fp 0.10) and it takes
  you. It has its own HUD chip with a countdown bar, its own telegraph
  (`RIP CURRENT 40 m · CARVE UP`) and its own section.
- **PEARL (new rare pickup + power-up).** A pink iridescent pearl, 3-5 per ride (endless: many).
  Grabbing one starts **PEARL RUSH**: x3 points on top of everything for 10 s, fever pinned,
  pearl spray off the board, banner, chime, HUD countdown chip. `pearlG/pearlMat/pearlHaloG`.
- **THE CHANNEL section** (`SEC.rip`, obj ESCAPE 3 RIPS, mul 1.5) joins the section shuffle.
  The churn fades out as you pass through it, so it never fills the lens with slabs.
- **Two new beaches**: **12 Rip Channel** (rip-heavy, 2050 m) and **13 Big Wave Day** (20.5 m
  wave, curl 1.9, everything at once, 2400 m, 2 lives) before Score Attack. Rips also run in
  endless and in Score Attack's hazard mix.
- **Menu rebuilt to fit**: tighter title/how-to/keys/cells, panel scrolls if it still does not
  fit. 13 beaches + the bonus mode now all fit on one screen with RIDE visible.
- **Debug switches**: `?all`, `?lvlN`, `?play`, `?auto` read from the query string as well as the
  hash (the shot tool cannot deliver a fragment); `__surf.rip(n)` / `__surf.pearl(n)` spawn hooks.
- **Polish**: section noun map completed (no more UNDEFINED), `FIRST RUN — score set` instead of
  `beat 0`, `no score yet` in the endless HUD, rips-escaped + pearls rows in the results panel,
  chips cleared on toMenu().

### Verified with shot.mjs (zero console errors on every run)
Menu with 13 beaches, Rip Channel at 3/4/8 s, a rip approaching and one you are inside of,
pearl pickup + PEARL RUSH on Big Wave Day and in Score Attack, aerials over beach 4, the
results panel, and the fail panel.

### Still weak — start the next round here (be honest)
- **The rip churn is still boxes.** 78 small translucent white boxes read as foam flecks from
  down the line, but up close they are boxes, not water. The right fix is camera-facing sprites
  with a soft foam texture (the group is non-uniformly scaled, so they must live outside it or be
  compensated), plus a darker "oil-slick" core.
- **The rip sheet is barely doing anything.** It is a curved patch on the face at 0.55 opacity;
  at this camera angle it contributes haze more than reading. Either give it real contrast
  (dark + streaky enough to see) or delete it and let the churn + particles carry it.
- **The rip drag can kill an auto-player instantly** (speed loss + wall rise stack). Balance pass
  needed: maybe 0.35 pull and no wall rise for the first second.
- **Composition is still face-dominated** (R11/R12 note): 55 % of the frame is wave face. The
  CURVED reef line (lip x as a function of z) is still the single biggest remaining win.
- **The beach is still a uniform strip of evenly spaced props**, the rider is still a dark blob
  with no rim light or contact shadow, jellies still read as neon worms, the night water is still
  too bright, and score pops still spawn at a fixed screen offset.
- **No audio change with sections, fever, rips or pearl rush** — big moments are visual-only.
- **PRO mode is still just a multiplier + a star.**
- **Pearls have no telegraph until they spawn** (a banner fires when one appears, which is late);
  they should be visible on the horizon or hinted by the water glowing.
