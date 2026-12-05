# GHOSTHUNT — first-person flashlight wisp catcher (factory 13)

## Pitch
Dark foggy mansion, a flashlight and a viewfinder. Aim, CLICK, the wisp bursts into sparks and
"+100" floats up. 9 floors, 8 wisp species, per-floor **CURSES**, an endless **Vigil**, combos,
bounties, star-gated RELOADS, 3 hearts, 1-3 stars per floor, best scores saved. `#all` opens all.

## Rounds 0-9 (summary)
- **R0** WASD + drag-look + click-snap, seeded floors, chandeliers, portraits, particle pool,
  Web Audio, level select with stars/locks, `#all`.
- **R1** fixed W/S + black room, aim feedback, pointer lock + sensitivity + sprint + spirit sense
  + pause, damage telegraph, `__dbg()` hooks.
- **R2** art pass — spectre rebuilt, OutputPass fix, film grade, volumetric beam, viewfinder HUD,
  captured-polaroid strip.
- **R3** species table `SPEC`, floors 7-8, per-floor `mix`, the endless **Vigil** with waves.
- **R4** readability + juice + goals: rebalanced lights, recharging sense + edge chevrons, capture
  shockwave/suck/hit-stop/slow-mo, procedural score, bounties = stars.
- **R5** silhouette rewrite (hooded robe + cowl), hearth fixed, near-fade.
- **R6** bug/controls round — light budget rebuilt, `GHOST_FS` rewritten, spawn overlaps fixed,
  first wisp placed dead ahead, floating-text columns, lose panel rebuilt.
- **R7** art direction — one palette per floor (`THEME` + `applyTheme`), real wood/wall/ceiling/
  stone/rug textures, glass aura killed, floor light pool + camera bounce, brass UI language.
- **R8** the readability round — every part of the head fades with the robe; species MIRROR (echoes)
  and SWORN (chained pair); floor 9 THE CHAPEL; spirit sense made visible.
- **R9** depth + variety — big bright eyes, per-floor **CURSES** with score multipliers, species
  **EMBER** (lit fuse, detonates in your face), 16 wall sconces, softer damage, star-land win
  panel, star-gated **RELOADS**, pars retuned, bestiary/how-to updated.
- **R10** full-playthrough polish — the robe geometry rebuilt (figure profile, wide shoulder step,
  sleeves on every species, `gl_FrontFacing` hood), two eyes instead of one, torch exposure cut,
  wallpaper lattice, props pushed into the middle distance, menu deco wisps no longer leak into
  real floors, curse banner, vigil wave 1 nerfed, spirit sense made blazing, burst whites tamed.

## Round 11 — BUGS, CONTROLS, CAMERA, GAME FEEL (this round)
Played start -> FLOORS -> floor 1 -> walk -> lock-on -> snap -> spirit sense -> pause -> win, and
read every PNG. **The 10 worst problems and the fixes:**

1. **THE BOTTOM 45% OF EVERY FRAME WAS BARE FLOORBOARDS.** The single most "unfinished" thing in
   the game. Fixed three ways: a long **runner rug** from the spawn into the middle of the hall, a
   **mat under your own feet**, and a third side runner (mirrored on odd floors); `EYE` 1.70 -> 1.60
   so the near floor compresses; default pitch +.035 so the lens opens a hair above the horizon.
   The opening frame is now a corridor of carpet leading to the first wisp instead of a brown plain.
2. **THE RUG WAS A LANDING PAD.** Five concentric circles stretched over a 9 m plane read as a
   sci-fi target. `rugTex` now draws a diamond medallion, corner vine scrolls and a fine woven
   lattice instead — it reads as a parlour carpet at every distance.
3. **YOU LOST A HEART IN THE FIRST FIVE SECONDS ON FLOOR 1.** A tutorial that punishes you for
   walking. Floor 1 now gets 8 s of no-aggro grace and 5 s of invulnerability (3.2 s elsewhere).
4. **THE WISP WAS A TRAFFIC CONE.** R10's profile was still a near-straight taper from hem to
   shoulder, so at 10-25 m it was a triangle with eyes. The profile is now an **hourglass** (narrow
   .23 hem, .20 waist, a hard step out to .46 at the shoulders), plus a new **SHOULDER MANTLE**
   lathe (a cloak thrown over the shoulders, max r .51) and a **glowing hem trim** ring that pins
   the bottom edge. It reads as a hooded figure across the whole room now — biggest art win since R10.
5. **THE HOOD WAS A WITCH'S HAT.** The cowl peaked at y .64 with a needle point. Rounded and lowered
   to .575 with a wider crown, so it reads as a cowl from the front.
6. **FIRING HAD NO WEIGHT.** A snap was a sound, a white rectangle and 0.28 of shake. It now also
   **kicks the camera** (recoil: pitch up + a hair of drop, settling in ~180 ms) and throws a real
   point light down the barrel from 1.1 m in front of the lens, so the room flashes with the shot.
7. **MOVEMENT WAS SILENT AND SLIPPERY.** Acceleration 13 -> 20 (braking 9 -> 15) so a tap of W
   moves you the same frame. **Footsteps** are now driven off the actual speed: a filtered noise
   thud + a low body tone per step, faster when sprinting, plus a small dust kick under the boot
   every third step.
8. **THE RETICLE WAS FOUR FLOATING CYAN SQUARES.** 13 px corner boxes with 2 px borders read as
   four little boxes, not a viewfinder. Arms are 20 px, the box is tighter, and a faint ring ties
   the four corners together (it lights cyan on lock).
9. **THE LOCK BRACKET WRAPPED HALF THE GHOST.** `boxH` used a .52 factor and a 300 px cap, so a
   200 px wisp at 6 m sat in a 100 px box and the marker looked like decoration. Factor .92, cap 460.
10. **BOUNTY CHIPS AND THE HINT WERE UNREADABLE / PERMANENT.** Chips were 10 px #9d8f78 on a dark
    room: now 11.5 px warm ink on a heavier plate with a text shadow. "AIM AT A WISP AND CLICK"
    used to sit over the flash bar forever; it now fades itself out after 11 s.
Also: the floor light pool (a big orange blob under the camera) cut from .20 to .115, and the
ceiling emissive from .52 to .26 — together these kill the "glowing gym floor" and the orange
neon-looking rim along the top of every wall.

## Verified this round
Zero console errors on load, on `#all`, and through menu -> floors -> floor 1 -> walk -> lock-on ->
snap (combo, +100, polaroid, flash light) -> spirit sense -> pause -> resume -> the Vigil.

## Still weak (start the next round here)
- **A blown-out white rectangle in the middle of the Vigil / cellar floor** (the hearth or a light
  shaft plane is fully clipped to white at 10-15 m). Visible in `shots/ghosthunt-10-02-vigil.png`.
- **The runner rug's medallion is stretched** by the 4.2 x 11 plane into long chevrons; each rug
  needs its own texture repeat (or a border-only tiling runner) so the pattern stays square.
- **The wisp hem trim is a hard bright bar** — it should fade at the sides and sit lower.
- **No floor clutter within 3-6 m** other than rugs: no papers, debris, a toppled chair. The
  mid-distance is still furniture-only and the furniture is boxy.
- **RELOADS are still mechanical only** (no lens tint / HUD skin / photo-frame unlock).
- **Nobody has listened to the music**; it is verified to run, not to be good.
- Floorboards still tile visibly on the big floors; chandelier bloom is still hot up close.
