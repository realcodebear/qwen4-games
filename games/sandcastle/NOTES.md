# Sandcastle Defense — notes

## Pitch
Beach tower defense on a small 3D island. **14 foe kinds**, **19 beaches** + an **Endless Tide**
bonus mode, 5 bonus goals per beach, 3-card tide gift draft, 2 tide powers, 6 towers.
- Debug hashes: `#all`, `#lvlN`, `#win`, `#lose`, `#cast`, `#dbg`; `window.DBG`
  (start, give, place, spawn, skip, win, lose, state, towers, foes, draft, zoom, setel, surf, ...).

## Rounds before R18 (summary)
- **R00-R02** built: 6 towers, wall-blocking AI, predictive lobs, pooled particles/chunks/rings/
  floats/HP bars, Web Audio sfx, menus, stars, burrow telegraphs, shake, hit-stop; camera rig,
  ghost footprint, art direction (shader ocean, sand + bump, PMREM env, ACES, sky dome).
- **R03-R06** content + camera: shellback, sandworm, sun ray, crab trap, beaches 9-12, unlock curve,
  score/medals/GOLD, mission strip, ambience, real terrain, end screens, camera rewrite.
- **R07-R08** coast wobble, dunes, tide jelly, reef medic, beaches 13-15, ENDLESS TIDE, decor.
- **R09-R10** tide powers, 3-card gift draft (12 perks), wave escalation, camera refit, damage
  numbers, castle damage state; enemy models rebuilt into real crabs/worms/jellies.
- **R11-R12** shared geometry cache, combat feedback, lighting contrast, SVG draft icons; then an
  ART DIRECTION pass: ocean shader rewritten, surf ribbons on the real coastline, grading, HUD.
- **R13-R14** spitter goo / broodmother / sandhopper + AI; camera pitch, beaches 16/17, 5 bonus
  objectives with live HUD chips, king boss bar, streak as a shell multiplier.
- **R15** full playthrough polish: coastline-fit camera, HUD toast column, end-card identity lines.
- **R16** bugs/controls/feel: no fake frame-one objective toasts, no stale red range ring, end card
  became a side panel, poster title, readable damage numbers, burrow TELEGRAPH before every wave,
  rejected-placement feedback, wider zoom, firmer foe separation.
- **R17** art direction: sea shader retuned (depth ramp, narrow crests, speck whitecaps), torn surf
  edge, water fades over dry sand, dense surf lace, global CSS grade, tower pennants, contact
  shadows under towers, poster menu, end camera pulled back.

## Round 18 (this round) — NEW CONTENT: three new foe MECHANICS + two new beaches
### The 10 worst things seen at the start of the round (10 screenshots)
1. **No new content since R14.** 17 beaches, 11 foes, all of them reskins of nine mechanics that
   shipped in R13. The brief for the round was content and the game had none.
2. **HUD goals showed a green tick on frame one.** GOLD RUN and IRON SAND read `✓ … +300` before a
   single crab had spawned, so the run looked like it had already paid out.
3. **The menu poster had no beach on it** — the near shore was cut off by the bottom edge of the
   frame at every menu load.
4. **The sea still had fog on it.** Wide crest bands + whitecaps smeared into long soft white arcs
   across the mid-distance water; the island looked like a cookie in milk.
5. **Build spots were flat cyan discs** — a debug overlay painted on the sand.
6. **Grounded foes had no contact shadow** (only flyers/floaters did), so crabs and worms looked
   pasted onto the beach.
7. **Nothing in the game could switch a gun OFF.** Every threat was "more HP" or "more damage"; the
   defensive line had no reason to be re-arranged mid-wave.
8. **Nothing threatened your economy.** Shells only ever went up; the purse had no failure state.
9. **Chip damage always worked.** No foe made a drip-gun useless, so the strongest tactic never
   changed.
10. **Draw calls 380-400 in the late beaches** with nothing instanced (open since R11).

### What changed
- **INKSQUID** (`squid`) — a stand-off foe with its own squid model (indigo mantle, webbed fins,
  glowing ink sac, trailing tentacles). It stops at 7 m and lobs a pooled ink jet at a TOWER: the
  tower is **JAMMED for 5 s** — no fire, sagging, ink dripping, dark decal, "JAMMED" popup, and a
  CLEAR burst when it recovers. Sun rays go dark too. This is the first mechanic that turns your
  own defence off, so the layout has to be spread out.
- **LEECH** (`leech`) — a wet dark slug with a pink sucking mouth. Every bite it lands (wall or
  castle) **drinks shells out of the purse** (`stealShells`): a pink burst, `-n SHELLS` float and a
  toast at 10+. The economy finally has a fail state.
- **WARDEN** (`warden`) — a coral totem with a floating ward-orb. Every 3.4 s it raises a **shield
  bubble** over every foe within 6.4 m; shields absorb damage before HP (`e.sh`, bubble mesh,
  "BLOCK"/"SHIELD DOWN" feedback), so chip damage stops working and you need burst.
- **Beach 18 "Ink Tide"** (6 waves, squids + spitters + kings) and **beach 19 "Leech Reef"**
  (7 waves, leeches + wardens + everything), each with a hint line that teaches its mechanic.
  Endless Tide now mixes squids/wardens/leeches in from tide 11/12/13. Menu copy is generated from
  `LEVELS.length` / `Object.keys(FOES).length` so it can never lie again.
- **Goals no longer lie**: an on-track-but-unbanked goal is an amber `◆` chip (`.mchip.obj.hold`);
  only progress goals (EARLY BIRD, CRAB CRACKER) or a finished run turn the green `✓`.
- **Sea retuned again**: crest highlights and whitecaps cut (threshold .955→.985, mix .55→.30,
  crest add -35%). The mid-distance water is deep blue with foam only on the actual coast.
- **Build pads restyled**: packed-sand disc + warm amber rim + a bobbing shell marker instead of a
  cyan debug ring.
- **Contact shadows for every grounded foe** (scale follows the foe, hidden while burrowed).
- **Menu camera** d=34→42, lift -152→-116: the whole island and its surf now fit in the poster.
- Verified headless: menu, beaches 1/12/18/19, build, combat with all three new foes, ink jam,
  endless run + loss — **zero console errors**, 57-60 fps.

### Still weak (honest list for round 19)
- **The new foe models are small at gameplay zoom.** The squid and leech read as coloured blobs
  from d=30; they need a bigger silhouette or a ground marker (ink stain / shell-drain trail).
- **Large square grid artefacts in the water** at grazing angles (visible bottom-right on the end
  screen) — value-noise cell seams in the sea shader. Needs a better hash or a 3rd octave.
- **Draw calls 380-400, still nothing instanced.** Foe/tower merge and instanced decor are both
  still open since R11.
- **The sand is still one flat tan value**; the large-scale colour breaks (shell hash, seaweed
  litter, damp patches) proposed in R17 were never done.
- **Hermit crabs and jellies are still pale-on-pale** — low contrast against dry sand.
- **No hover highlight on an existing tower, no keyboard placement**, and the ink jam has no
  countdown ring on the tower itself (only drips).
- **Draft icons are still gradient circles with line glyphs**, and the draft backdrop dims the
  island to almost black.
- **The two new beaches are unbalanced by eye only** — no playtest of the ink/leech pressure curve.
- No music change with the fight, and the end card pops in while the camera is still sliding.
