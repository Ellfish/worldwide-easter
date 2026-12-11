# Worldwide Easter

A calm, exploration-only egg hunt. The boy wanders an endless meadow collecting
painted easter eggs. Find **12** and you win. No dinosaurs, no boxes, no way to
lose — just walking, spotting, and eating eggs.

Single-file HTML5 Canvas game — vanilla JavaScript, no dependencies, no build
step.

## Play

Open `index.html` in any modern browser (double-click it).

| Action | Desktop | Touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Tap where you want him to go; drag to steer |
| Collect an egg | Walk into it | Walk into it, or tap it |
| Stop | Release the keys | Tap the boy |
| Restart | R, or the restart chip | Tap the restart chip |
| Mute | M, or the speaker button | Tap the speaker button |
| Win | Collect 12 eggs | Collect 12 eggs |

- Eggs are scattered across the endless meadow. Five appear near the start;
  the rest spawn off-screen around you as you explore.
- Walking close to an egg collects it: it flies to the boy, he eats it, and the
  count goes up when he chomps.
- The win card waits for the final eating animation before appearing.
- There is no losing state. Restarting clears the world and the count.

## The main knobs

Everything tweakable is in the `CONFIG` block at the top of the `<script>` in
`index.html`.

```js
const CONFIG = {
  EGGS_TO_WIN:        12,    // ← collect this many eggs to win

  SPAWN_RING_MIN:     600,   // new eggs appear this far away (off-screen)
  SPAWN_RING_MAX:     1100,
  EGG_DENSITY:        14,    // eggs kept alive near the player
  INITIAL_EGGS:       5,     // friendly eggs visible at the start
  INITIAL_EGG_MIN:    170,
  INITIAL_EGG_MAX:    460,
  EGG_PICKUP_RADIUS:  34,    // walk this close to collect

  PLAYER_SPEED:       220,   // pixels / second
  EAT_ANIM_SECONDS:   0.6,   // flight + chomp once an egg is collected
  // ...
};
```

You can also tweak live from the browser console:

```js
WORLDWIDE_EASTER.CONFIG.EGGS_TO_WIN = 3;
WORLDWIDE_EASTER.restart();
```

## How the endless world works

- Player, camera and eggs use world coordinates; the camera smoothly follows
  the boy, so the meadow is effectively endless.
- The game keeps `EGG_DENSITY` uncollected eggs alive within `SPAWN_RING_MAX`
  of the player. New eggs appear in a ring 600–1100 px away and are rejected if
  they would appear on-screen or too close to another egg.
- Collected eggs vanish (with sparkles) and replacements spawn out in the
  meadow. Uncollected eggs persist — the world remembers where you have been.
- The ten egg designs are all carried over: zigzag, dots, waves, swirl,
  stripes, stars, hearts, diamonds, confetti and triangles.

## Milestones delivered

| Milestone | What it adds |
| --- | --- |
| M0 | Clone scaffold, Worldwide Easter rebrand, purple swirl-egg favicon |
| M1 | Scattered wild eggs, ring spawning, walk-over pickup, mobile tap-to-collect |
| M2 | Dinosaurs removed everywhere; boxes only ever contain eggs; no death state |
| M3 | Boxes removed everywhere; eggs in the meadow are the only source |
| M4 | Box-free title composition, clean win screen, dead code removed, docs |

## Files

- `index.html` — the entire game (markup, CSS, JavaScript, CONFIG)
- `BUILD_PLAN.md` — the plan and acceptance checklist
- `README.md` — this file

The original dinosaur game remains separately at
`C:\Users\elliot\repos\personal\dinosaur-easter`.
