# Crypt Cleaver — notes

## Pitch
3/4 angled 3D melee arena crawler. Knight in a torch-lit crypt: WASD move, mouse aim, click/Space
slash, Shift/RMB dash-roll with i-frames. Clear 3-4 WAVES -> portal opens -> ride it down.
**24 hand-built depths** + Endless, 6 biome palettes, hazard terrain, an unlit-depth mode,
**20 foe families** incl. ELITES with affixes, per-depth **BOUNTIES**, a between-depth boon draft,
a relic altar, score + best-per-depth, stars, localStorage.
`#all` = all unlocked, `#lvlN` jumps straight to a depth.

## Earlier rounds (compressed)
- **R0-R3** skeleton (menu/select/play/win/lose, pooled particles, WebAudio, endless), floor+wall
  texture, camera, sword-trail shader, telegraph rings, pause, combo, coins; warm/cool light rig +
  colour grade (**grade must run BEFORE bloom** or the frame renders half dark); relic altar, dais.
- **R4-R6** boon draft, traps + lava, full sound design + reverb, boss phase two, per-family death
  VFX, second wind; legibility pass; **ring-discipline AI** (only 1-3 foes close in, the rest orbit)
  — the single best change to the fights.
- **R7-R8** killed every placeholder look; BULWARK (flank for 2.5x), SPLITTER, BONEWRIGHT,
  THE GRINDER, UNLIT DEPTHS, depths 13-16.
- **R9-R10** lens + a **screen-space solver** that keeps the knight in a fixed box; the lighting rig
  was inverted (fire is the key); the slash became a narrow streak; pillars fade on line of sight.
- **R11-R12** WAVES (every depth is several companies), score + best-per-depth, economy, chain
  payouts; camera pitch settled ~44 deg, hero rebuilt against a silhouette test.
- **R13** SPITTER (acid pools), MIMIC, BURROWER, **ELITES** with FRENZIED / WARDEN / VOLATILE
  affixes, depths 17-20, pincer waves, boss-count fix.
- **R14** combat-curve retune, roster nearly doubled at the front, **BOUNTIES**, chain counter
  widget, **off-screen threat pips**.
- **R15** killed the additive white blob system; floating text clamped; sticky select footer.
- **R16** THE FIRST TEN SECONDS: approach beat, a real reticle with a "swing now" state, hit
  markers, aim assist, a lens-locked parapet, spawn tells changed to embers.
- **R17 ART DIRECTION**: pitch 42.6 -> 34 deg and the lens 1 m closer (the biggest visual change in
  the run — it finally looks like a room), the parapet built merlon by merlon and held to the bottom
  11%, the hero's BACK built (scabbard, gilded hem, heraldry, gold pauldron trim), the reticle given
  a black keyline, the wake reduced to an edge, one carved QUEST PLATE, traps turned into light,
  bone value darkened.

## Round 18 — NEW CONTENT: TOTEM (healer), BALLISTA (rail lane), CHAINMAUL (hook), grave spears, depths 21-24
NDEPTH 20 -> 24, star total 72. Boss bar moved to the bottom of the frame, corner framing clamp
4.2 -> 3.0 m, slash wake back up to 0.70 alpha, totem mend made local, chainmaul value pass.
Zero console errors on every route shot that round.

## Round 19 — FUN AND DEPTH: AN OATH, FURY, AND THE ROOM FINALLY HAS A SURFACE
Brief: difficulty curve, variety, goals, rewards, juice, reasons to replay. I shot the menu, select,
depth 1 at rest/moving/slashing, depth 7 on nightmare with fury live, the win panel, the death panel
and an autopilot run of depth 12; zero console errors on every route.

### The 10 worst problems I saw
1. **NO DIFFICULTY CHOICE AND NO REASON TO PLAY TWICE** (open since R11). One difficulty for the
   whole game; the only reward for a clear was a number on a card.
2. **EVERY FOE IS AN UNTEXTURED SOLID** (open since R15). Glossy green balloons, matte boxes.
3. **THE FLOOR IS ONE TILING** — a 14x10 repeat of the same slab with a radial shade on it. No wear
   paths, no large-scale variation, nothing at room scale.
4. **THERE IS NO AIR** — a lit room with 200 cubic metres of nothing in it. No dust, no haze.
5. **THE CHAIN HAS NO PAYOFF.** Eight kills paid plunder and then the number forgot about you;
   playing well felt exactly like playing normally.
6. **THE CURVE TRAILS OFF.** The autopilot cleared depth 1 in 21.8 s taking zero hits, and by depth
   10 the last company was the shortest fight in the room.
7. **THE WIN PANEL IS A DEAD END.** A brown slab with three grey cards; the real action ("pick a
   boon and go down") is the least rewarding-looking thing on it, and the bot sat on it for 70 s.
8. **THE OATH/HUD HAD NO STATE READOUT** — nothing on screen said what rules you were playing under.
9. **THE PARAPET IS STILL A CANVAS** (open since R15) and still reads as a dead letterbox strip.
10. **NO TOUCH OR GAMEPAD** (open since R11).

### What I changed
- **AN OATH — two difficulties.** NORMAL and NIGHTMARE, chosen on the depth screen (or TAB from the
   menu or the depth screen). Nightmare: +45% foe health, +12% pace, crowned foes from depth 3
   instead of 6, 38% less mercy after a hit — and it pays **x2 score and x1.8 plunder**. The choice
   is persisted, shown as a red `OATH · NIGHTMARE` chip in the HUD and a hint line on the way in.
- **FURY — the chain payoff.** A 12-chain sets the knight alight for 7 s: swing rate 0.25 -> 0.135 s,
   +1 damage, +12% pace, ember wake, a burning HUD plaque with a draining bar, a shockwave, an FOV
   kick and a four-note sting. Every further kill inside it refills +0.5 s; taking a hit ends it.
   This is the first thing in the game that turns "I am playing well" into "I am a weapon".
- **THE LAST COMPANY.** From depth 4 the final wave arrives with duplicate foes bolted on (2 extra,
   3 from depth 7, 4 from depth 10) and the banner says `THE LAST COMPANY / IT COMES TWICE`. The
   depth no longer ends on its shortest fight.
- **GRIME ON EVERY FOE.** One shared 128 px noise canvas (blotches, speckle, runnels) is multiplied
   into every standard material on every foe at spawn and drives its roughness map, with metal toned
   down. All twenty families are stained and matted now for the cost of one texture.
- **THE FLOOR HAS A SECOND, NON-TILED SHEET.** Great damp blotches, five trodden wear paths, drag
   scars and radiating cracks, drawn once at room scale on a lit transparent plane above the tiles.
- **AIR.** Two hundred dust motes hang in the room volume, rising and swaying, twinkling, fading with
   height and distance, dimmed in the unlit depths. They read as dust in the torch pools.
- **Debug hooks** `DBG.oath(i)`, `DBG.oathNow()`, `DBG.fury()` for headless testing.

### Verified headlessly
menu, depth select with the oath row and TAB, depth 1 at rest / moving / slashing, depth 7 on
NIGHTMARE with the oath chip and a live FURY, the win panel, the death panel, autopilot on depth 1
and depth 12. **Zero console errors on every route.**

## What is still weak (honest, for round 20)
- **NIGHTMARE IS UNTUNED.** +45% hp is a guess and the mercy cut may be brutal on a pack; nobody has
  cleared a depth on it by hand. There is also no separate best-score table per oath — nightmare
  scores simply sort higher on the same card.
- **FURY HAS NEVER BEEN EARNED IN A REAL RUN.** The bot cannot hold a 12-chain, so the whole mechanic
  has only been seen forced through a debug hook. Whether 12 is the right threshold is unknown.
- **THE LAST COMPANY IS BLIND SCALING.** Duplicating foes makes the last wave longer, not smarter —
  no new family, no affix, no formation. A surge that adds an ELITE or a pincer would be better.
- **THE WEAR SHEET IS ONE DRAW FOR EVERY ROOM.** The paths are random per build, so two depths never
  look alike, but nothing is authored: the paths do not lead to the doors or the dais on purpose.
- **THE GRIME IS UNIFORM.** Every family gets the same stain at the same strength; a bone wraith and
  an iron bulwark should not share a roughness curve. Per-family tints are the next step.
- **THE WIN PANEL IS STILL A BROWN SLAB** and the boon cards are still the dullest thing on it.
- **THE PARAPET IS STILL A CANVAS** and **STILL NO TOUCH OR GAMEPAD** — both open since R15/R11.
- **THE CAMERA STILL SWINGS WITH THE CURSOR.** Aiming 3 m away throws the knight to the bottom-right
  of the frame with the fight off to one side; combat framing is still aim-driven, not fight-driven.
