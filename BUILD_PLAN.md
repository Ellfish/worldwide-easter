# Worldwide Easter — Build Plan

> **Status:** Implemented in `index.html` (M0–M4 complete and verified).
> The landmark world is live through **M10 visual polish** — all 28 landmarks
> redrawn to match the real monuments, environments matched to real-world
> surroundings (Eiffel/Buckingham/Colosseum are city plazas), two eggs per
> landmark zone (one hidden behind the landmark itself, one cover-hidden path
> egg), and a shuffled landmark deck so no landmark repeats until all 28 have
> been seen. Behind-egg occlusion is pixel-verified: 27/28 fully hidden.
> Source game: `C:\Users\elliot\repos\personal\dinosaur-easter\index.html`
> (single-file, no dependencies). This clone lives in its own folder and leaves
> the original game untouched.

A calm, exploration-only egg hunt. The boy roams an endless meadow collecting
easter eggs that are scattered around the world. Find 12 and you win. There are
no dinosaurs, no boxes, no losing — just walking, finding, and a celebration at
the end. Later prompts will describe world features that make the hunt more
interesting; this plan builds the clean base they will plug into.

## Scope for this iteration

1. **Rename** everything to **Worldwide Easter** — page title, title-screen
   lettering, canvas label, console/debug API, docs.
2. **Remove dinosaurs from every aspect** — art, spawning, danger circles,
   countdowns, grace timer, sounds, death/dying/game-over, title art, config
   knobs, docs.
3. **Remove boxes from every aspect** — box sprites, box spawning, the
   SPACE/TAP-to-open prompt, address-free debris, box config, title art.
4. **Eggs live directly in the world** — the ten painted egg designs are kept
   and scattered around the meadow like the boxes used to be: procedurally
   placed in a ring around the player, never spawning on-screen, world
   remembers where you've been.
5. **One end state:** collect `EGGS_TO_WIN` (12) eggs → YOU WIN. No getting
   eaten, no dying, no GAME OVER.

## What carries over unchanged

- The boy: green cap, long shaggy hair, grey Christmas-dot top, black pants,
  sparkly yellow gumboots — all four facing directions.
- All ten egg designs (zigzag, dots, waves, swirl, stripes, stars, hearts,
  diamonds, confetti, triangles) with the smooth rounded silhouette.
- The egg being eaten: fly-to-the-boy animation, chomp, crumbs, "+1" popup,
  warm screen flash; the win card waits for the final eating animation.
- Endless meadow: camera follow, deterministic flowers/grass, depth sorting.
- Controls: arrows/WASD, tap-to-walk + drag steering (phone/desktop), tappable
  restart chip, R restart, M mute, rotate hint for portrait.
- HUD (eggs / 12 with progress bar), confetti win screen, Play Again,
  purple-egg favicon (the lavender swirl egg, variant 3), DPR-aware scaling,
  single-file structure, CONFIG-knob pattern.

## Removal checklist — dinosaurs

| Area | Remove |
| --- | --- |
| CONFIG | `DINO_GRACE_SECONDS`, `DINO_CHANCE_BASE/RAMP/CAP` |
| State | `dinos[]`, `speciesBag`, `deathTimer`, `tickCooldown`, `dying`/`gameover` states |
| Logic | `nextSpecies`, `updateDinos`, `killPlayer`, death-before-win ordering, box content rolling |
| Art | `drawTRex`, `drawRaptor`, `drawSpino`, `drawDinoSprite`, danger circles, countdown rings/badges, title T-Rex |
| Sound | danger alarm, countdown tick, death, game-over |
| FX | CHOMP burst, hat-pop particle, red flash/shake on death |
| UI | GAME OVER card, "A dinosaur ate you!" copy, egg-count-on-loss row |
| Input | tap-a-box logic (dies with boxes), nothing dino-specific remains |

## Removal checklist — boxes

| Area | Remove |
| --- | --- |
| CONFIG | `BOX_DENSITY`, `INITIAL_BOX_*`, `INTERACT_RADIUS` |
| State | `boxes[]`, `promptBox`, `openQueued`, `touchOpenBox`, `walkBox` |
| Logic | `addBox`, `seedBoxes`, `spawnRingBox`, `countNearBoxes`, `boxSpacingOK`, `nearestBoxInRange`, `updateBoxSpawning`, `tryOpenBox`, `openBox` |
| Art | `drawBoxSprite` (closed + flattened debris), box wobble |
| UI | SPACE/TAP "OPEN" prompt bubble, title box art |
| Sound | box-pop |
| Input | Space-to-open, tap-a-box auto-walk (replaced by tap-an-egg) |

## New / changed systems

**Scattered eggs.** An `eggs[]` array of `{ x, y, variant }`. The old box
spawner becomes the egg spawner: keep `EGG_DENSITY` eggs alive in a ring
(`SPAWN_RING_MIN`–`MAX`, off-screen only), seed a few friendly eggs near the
start (the old `INITIAL_BOX_*` idea), and skip placement checks that involved
dinosaurs. Eggs draw at roughly 1.25 scale with a soft shadow and a gentle
sparkle so they read on the meadow without cluttering it.

**Pickup.** Walking within `EGG_PICKUP_RADIUS` (~34px) collects an egg: it
launches into the existing fly-to-boy/chomp animation, the count increments
when eaten, warm flash + sparkles fire, and the egg vanishes from the world.
The old 1-second box pause is gone — eggs are already sitting in the world, so
they fly straight to the boy. Tapping an egg walks him over and collects it on
arrival.

**States.** `TITLE → PLAYING → WIN`, plus instant restart. `DYING`/`GAMEOVER`
are deleted; the win check stays "after every eating animation finishes".

**Title art.** Boy plus floating eggs and a big showcase egg (no box, no
T-Rex). New tagline, e.g. *"Find 12 eggs hidden around the world!"* Controls
line: move + restart + mute (no open-box hints); touch line becomes
"TAP to move · walk into eggs to collect".

**Win copy.** Keep YOU WIN! + confetti + the 12-egg row; replace the
"dinosaurs are still hungry" line with **"Enjoy eating all your eggs!"**.

## CONFIG preview (new game)

```js
const CONFIG = {
  EGGS_TO_WIN:      12,     // ← the only end-game trigger
  EGG_DENSITY:       8,     // fewer eggs kept alive near the player
  SPAWN_RING_MIN:   600,    // new eggs appear this far away (off-screen)
  SPAWN_RING_MAX:   1100,
  INITIAL_EGGS:     5,     // friendly eggs visible at the start
  INITIAL_EGG_MIN:  170,
  INITIAL_EGG_MAX:  460,
  EGG_PICKUP_RADIUS: 34,    // walk this close to collect
  PLAYER_SPEED:      220,
  EAT_ANIM_SECONDS:  0.6,
  VIEW_W: 960, VIEW_H: 640,
  MAX_DT: 0.05
};
```

## Milestones

Each milestone leaves a runnable `index.html`.

### M0 — Scaffold + rename
Create the folder, copy the source `index.html`, rebrand to Worldwide Easter
(page title, title lettering `WORLDWIDE` / `EASTER`, canvas label, debug API
`WORLDWIDE_EASTER`), and swap the favicon to the **purple swirl egg**
(variant 3: lavender `#b487ff` base, gold `#ffe066` swirl, outline `#7a4fd0`).
**Run & test:** the game plays exactly as before under the new name; no console
errors.

### M1 — Scattered eggs (added alongside boxes)
New `eggs[]` entities, ring spawning, initial near-start eggs, walk-over pickup
with the fly/chomp animation and count. Boxes still exist and still work.
**Run & test:** eggs visibly dot the meadow; walking into one collects it and
the HUD counts up; both egg sources count toward 12.

### M2 — Remove dinosaurs
Delete everything in the dino checklist. Boxes now only ever hide eggs, so the
run is danger-free end to end.
**Run & test:** full 12-egg run with zero deaths possible; no dino art, sounds,
countdowns or danger circles anywhere; title shows no T-Rex.

### M3 — Remove boxes
Delete everything in the box checklist. Eggs in the world are now the only
source; Space does nothing; the prompt bubble is gone.
**Run & test:** collect 12 eggs purely by walking/tapping; tapping an egg walks
him over and collects it; win card appears after the final chomp; restart
reseeds a fresh egg field.

### M4 — Polish + docs
Title composition without box/T-Rex, new tagline and controls copy, win-screen
copy, remove now-unused sounds and knobs, tidy CONFIG comments, write fresh
`README.md` (this plan becomes `BUILD_PLAN.md`), optionally copy `LICENSE`.
**Run & test:** acceptance checklist below passes end to end.

## Edge cases & defaults (flag any you want changed)

- Eggs never materialise on-screen — they appear beyond the view edge, exactly
  like the old boxes, so nothing pops into existence beside you.
- The world remembers: uncollected eggs persist; collected eggs vanish with a
  sparkle (no debris).
- Tapping the boy stops him; drag steering, keyboard override and background
  cleanup all behave as before.
- Keyboard players collect by walking; the win still waits for the final eating
  animation before showing the card.
- Restart (R / chip / Play Again) reseeds the world and zeroes the count.
- A "pity"/ramp mechanic is unnecessary now — every egg is guaranteed progress.

## Final acceptance checklist

- [x] Grep of the built game code finds zero game-specific occurrences of
      `dino`, `species`, `grace`, `danger`, `boxes`, `promptBox`, `drawBox`,
      `CHOMP`, `gameover`, `death`, `shake` (CSS `box-sizing`/`box-shadow` and
      SVG `viewBox` excluded).
- [x] Fresh run: 12 scattered eggs collected by walking alone → YOU WIN after
      the last chomp; count lands exactly on 12.
- [x] Mobile taps: tap-to-walk, tap-an-egg auto-collect, restart chip; no
      SPACE/TAP-open prompt anywhere.
- [x] Title screen: Worldwide Easter lettering, boy + eggs only, new tagline.
- [x] No death path is reachable; no red flash/shake or hat-pop particles.
- [x] `node --check` passes; zero console errors.

## Files

```
C:\Users\elliot\repos\personal\worldwide-easter\
├── BUILD_PLAN.md               ← this plan
├── LANDMARK_WORLD_DESIGN.md    ← next phase: landmark world design
├── index.html                  ← the entire game (created in M0)
└── README.md                   ← written in M4
```

Optional afterwards: `git init` + GitHub, same commands as the original repo.
