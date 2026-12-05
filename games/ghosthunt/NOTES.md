# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a brass torch and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 10 floors, 10 wisp species + the house throwing furniture, per-floor CURSES,
an endless Vigil, combos, bounties, star-gated RELOADS, an S/A/B/C rank per floor, 3 hearts,
1-3 stars per floor, best scores saved. `#all` opens all.

## Rounds 0-15 (summary)
- **R0-R2** WASD + drag-look + click-snap, seeded floors, particle pool, Web Audio, level select
  with stars/locks, `#all`; pointer lock, sprint, spirit sense, pause; art pass, viewfinder HUD.
- **R3-R5** species table + per-floor `mix`, endless Vigil waves; readability + juice + goals;
  capture shockwave/suck/hit-stop.
- **R6-R8** bug/controls round; per-floor palettes, real wood/wall/stone/rug textures, brass UI;
  MIRROR echoes, SWORN chained pair, floor 9 CHAPEL.
- **R9-R11** per-floor CURSES with multipliers, EMBER, RELOADS, pars; robe geometry, torch
  exposure, curse banner, camera recoil + muzzle light, footsteps.
- **R12** lighting: cool moon fill, per-floor floor hue/sheen, rug textures at their own aspect.
- **R13** LEECH, THIEF, POLTERGEISTS, floor 10 BALLROOM, fifth bounty, five-chip HUD.
- **R14** pointer-lock whip fixed; floor grid scrolls; THE HOUSE WAKES; poltergeist/thief
  telegraphy; leech tether; reload identities; TARGET + rank; trail + chip collisions.
- **R15** wisp shader = fresnel smoke; cowl shrunk; win/lose/pause brass CARDS; moonlit windows.

## Round 16 (summary) — bugs / controls / camera / game feel
A first-person TORCH view-model was built (it did not exist before); the impossible volumetric
cone was deleted; the always-on presence glow that made every wisp a blue balloon was cut and the
fresnel rim light now carries the silhouette; point-blank range got a guard band; the reticle and
the lock bracket stopped drawing on top of each other.

---

## Round 17 — the ten worst problems, and what I did about them (this round)
Focus was **visual quality and art direction**. Reviewing eight screenshots of the real game, the
ten worst things were:

1. **THE GAME HAD NO BLACKS.** Every `fog`/`amb`/`sky` value in `THEME` was mid-value (floor 1's
   fog is `0x1f1726`, a 12%-luminance lavender). Because FogExp2 dissolves every far surface INTO
   the fog colour, that laid a flat mauve veil over the whole middle and far distance: every frame
   was one washed pink-grey box, and nothing in the room was dark. **Fixed:** fog/amb/sky/gnd are
   pulled to 42-55% in every one of the ten themes, so distance falls into darkness. This is the
   single biggest change of the round — the mansion finally has a value range (black ceiling, warm
   candle pools, cool moon rim) instead of a grey wash.
2. **THE TORCH WAS A GOLD CATERPILLAR.** The view-model was a barrel plus three FAT collar toruses
   at almost the barrel's own diameter, spaced along the axis — literally a segmented worm, and it
   was in the corner of every single screenshot for sixteen rounds. **Fixed:** rebuilt as a
   Victorian spirit lamp with four value bands: tapering blued-steel barrel, two THIN brass bands,
   a knurled focus collar (reeding drawn into the texture), a wide flared reflector with a lit
   inner dish and a beaded rim, and a walnut pistol grip with a brass butt cap and frame strap.
   The yaw is now INWARD (+.175) so the barrel recedes toward the reticle — the loop was still
   overwriting it with -.17 every frame, which is why it read as a telescope held sideways.
3. **A 400 px ORANGE SUN SAT ON THE TARGET.** `#beamhaze` and `#haze` were two stacked warm
   radials centred on the RETICLE — exactly where the wisp you are aiming at is. Every locked
   target sat inside a blown-out blob and the room lost its blacks again. **Fixed:** the beam
   spill is now locked to the TORCH side of the frame (bottom-right) at a third of the strength,
   and the lens haze is a cold, very faint bloom that does not touch the target.
4. **EVERY CANDLE WAS A GLOWING EGG.** `flameGeo` was a `SphereGeometry`, so the chandeliers read
   as two rings of fireballs hung from the ceiling with nothing under them. **Fixed:** the flame is
   a shared LatheGeometry teardrop (round base, drawn to a point), every chandelier candle now has
   a wax shaft and a brass bobeche, and the additive glow sprites are smaller and dimmer.
5. **THE FLOOR AND RUGS WERE A FLAT RED SMEAR.** The runner was an 11 m plane of saturated carmine
   (`0x8a2a3a`) filling the bottom third of every frame, and the floorboards were lifted 30% toward
   cream so they were the brightest surface in the room. **Fixed:** rugs are desaturated toward
   their own luminance and pulled down a stop (a worn madder brown, not a fire hose); floorboards
   take their hue from the floor palette, not the highlight colour, and are a stop darker.
6. **EVERY PIECE OF PLAYER CHROME WAS COLD NEON.** The title, the floor title card, the curse
   banner, the win headline, the bounty chips, the flash meter and the big buttons were all
   lavender or cyan — on a warm candlelit brass mansion. The clash was the loudest thing in every
   UI screenshot. **Fixed:** all player chrome is brass / candle-gold / parchment now. Cold hues
   belong to ONE thing only: the spirits themselves. The flash meter is a brass gauge with a warm
   filament instead of a cyan bar.
7. **THE WIN/LOSE CARDS WERE FLAT MODAL DIALOGS.** Dark purple rectangles with a hairline border,
   pasted on top of the game, and the stat grid had wrapped its longest row for eight rounds.
   **Fixed:** a brass-framed plaque — warm leather gradient, double bevel, four corner rivets
   drawn with radial-gradients — and `white-space:nowrap` on both grid columns, so no row can
   break. Verified: "UNTOUCHED +750 (3 hearts left)" is now one line.
8. **THE EDGE MARKERS PRINTED OFF THE SCREEN AND UNDER THE HUD.** The `INCOMING 31m` labels were
   clamped to the frame but not to the panels, so on floor 10 they sat half off the right edge and
   under the bounty chip row. **Fixed:** marker and label are both clamped to a HUD-safe rect that
   keeps clear of every panel (they can no longer separate either).
9. **THE TORCH LENS WAS A FLAT YELLOW STICKER** flush with the bell mouth, so the lamp read as a
   ladle. **Fixed:** a radial-gradient lens texture (hot core → brass rim) sitting BEHIND the rim
   and narrower than the bell mouth, so you read brass surround first and light second.
10. **THE MOON RIM DIED ON THE WIDE FLOORS.** Once the fog went near-black the Ballroom's left half
    went to solid black. **Fixed:** the moon key is stronger (.58 → .86); it lifts surfaces that
    face the windows without putting the fog blacks back.

**Also found while re-shooting:** a curse banner left on screen by the PREVIOUS floor stayed up over
the new floor's title card, so restarting printed two banners straight through each other. The
banner lane is now cleared on every `startLevel`.

## Verified this round
Zero console errors and 60 fps on: menu, floors grid, floor 1 play (walk, aim, snap, capture),
floor 10 BALLROOM with 13 wisps + poltergeists + thief, guard band, pause, win card with S rank.
~14 screenshots reviewed this round.

## Still weak (start the next round here)
- **THE TORCH STILL READS AS A LADLE, NOT A LAMP.** Better proportion and it is in frame now, but
  the barrel is a thin blue-grey tube and the grip is a dark stub; it needs the bell wider still,
  the barrel darker, and a HAND (or at least a gauntlet cuff) so it is visibly held.
- **THE WISP IS STILL A BLUE BALLOON AT 4-8 m.** It reads as a hooded figure at 8-14 m now, but up
  close it is a smooth glass vase with a hard white edge and a bright cyan pool at the hem. The
  cloak + sleeves + hands geometry pass is now FOUR rounds owed and it is the last big art gap.
- **THE FLOOR 10 BALLROOM IS STILL TOO DARK** on the left half even after the moon lift; its
  champagne palette needs its own treatment, not the global one.
- **POLTERGEIST PROJECTILES ARE FLAT CARDS** — a white/red slab that reads as a UI panel thrown
  at you, not furniture. They need to be a chair / a mirror / a candelabra in flight.
- **THE CENTER-SCREEN TEXT PILE-UP IS ONLY HALF FIXED.** The palette is consistent now but the
  title card, the curse banner, the bounty banner, the "HOUSE WAKES" banner and the float text can
  still all be on screen at once. A single prioritised message lane (one banner at a time) and
  float text anchored at the WISP's screen position are the real fixes; neither is done.
- **THE BOUNTY CHIP ROW IS AN ORPHAN** floating under the objective line, attached to nothing.
- **THE HEARTS ARE CARTOON PINK** and the spirit-sense eyes are violet; both are off-palette.
- **THE FLOOR SELECT CARDS HAVE NO IDENTITY** — no colour swatch, no thumbnail, locked cards are
  identical to each other, and the type is tiny.
- **THE VIGIL STILL HAS NO RANK, NO PER-WAVE BEST, NOTHING UNLOCKED.**
- **No audio for the thief panic or the leech tether**; the music has never been touched.
- **The loop rewrites every value a test hook sets**, so tuning still means editing and re-shooting.
