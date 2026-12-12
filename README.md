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

  LANDMARK_ZONE_SIZE: 1800,  // one landmark per world cell
  PATH_SPOT_MIN:       240,  // easier eggs sit closer to the approach
  PATH_SPOT_MAX:       340,
  EGG_SPAWN_RADIUS:   2600,  // density is measured within this radius
  EGG_DENSITY:          8,   // fewer eggs kept alive near the player
  EGG_PICKUP_RADIUS:    34,  // walk this close to collect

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
  the boy, so the world is effectively endless.
- Each 1800px landmark zone holds **two eggs**: one is tucked completely
  **behind the landmark's own silhouette** — invisible from the front, no
  twinkle, found by walking around behind the landmark — and one easier
  **path egg**, partially hidden behind an environment cover.
- The game keeps `EGG_DENSITY` (8) uncollected eggs alive within
  `EGG_SPAWN_RADIUS` of the player, drawing from nearby zone spots.
- Landmarks are dealt from a shuffled 28-card deck: **no landmark repeats
  until all 28 have been seen**, then the deck reshuffles.
- Collected zone spots are remembered and never respawn; uncollected eggs
  persist because the world remembers where you have been.
- The ten egg designs are all carried over: zigzag, dots, waves, swirl,
  stripes, stars, hearts, diamonds, confetti and triangles.

## Landmark world (M8 — all 28 landmarks)

The meadow is now a world of landmark dioramas. All 28 landmarks appear:

- **Uluru** in a red desert
- **Stonehenge** in a green field
- **Eiffel Tower** in a Paris city plaza (Champ de Mars gravel, buildings all around)
- **Brandenburg Gate** in a city square
- **Buckingham Palace** on its paved London forecourt with the Victoria Memorial
- **Leaning Tower of Pisa** on an Italian lawn
- **Sydney Opera House** on its harbour
- **Golden Gate Bridge** over the bay
- **Statue of Liberty** on her island
- **Mont-Saint-Michel** on its tidal flats
- **Easter Island** with its moai
- **Great Pyramid of Giza** in the desert
- **Petra** carved into rose-red rock
- **Angkor Wat** rising from jungle
- **Chichen Itzá** in the Yucatan green
- **Machu Picchu** on its terraces
- **The Colosseum** in a Rome piazza
- **The Acropolis** on its hill
- **Victoria Falls** with mist and rainbow
- **Blue Mosque** with domes and minarets
- **Taj Mahal** with its reflecting pool
- **The Great Wall of China** snaking over hills
- **Neuschwanstein Castle** above its alpine lake
- **Mount Fuji** with its snow cap
- **Potala Palace** with prayer flags
- **Sagrada Família** with its spires
- **Christ the Redeemer** overlooking the city
- **The Grand Palace** with golden Thai roofs

- Every landmark carries a small nameplate showing its **name and country**.
- One landmark per 1800px world cell, assigned deterministically — revisit a
  coordinate and the same landmark is there.
- Each landmark is drawn to resemble the real monument: the Eiffel Tower's
  curved legs, arch and lattice, Petra's two-storey Treasury, El Castillo's
  nine tiers and summit temple, Angkor Wat's five lotus towers and moat,
  the Taj Mahal's onion dome and chattris, the Parthenon's colonnade above
  Athens, and so on.
- Environments match real-world surroundings: Paris/London/Rome are city
  plazas with Haussmann-style buildings ringing the outskirts (trees still
  welcome), while deserts, jungles, harbours and alpine slopes keep their
  native decor.
- Ground colours blend smoothly over ~600px between zones, with environment
  decorations (spinifex, flowers, paving, waves, palms, ferns, columns,
  pines, rocks, snow) masking the transition.
- Each zone's **path egg** is partially hidden behind an environment cover —
  a red rock in the desert, a grey slab in the field, a bush in the park, a
  planter in the city, a fern in the jungle, rubble in the ruins, a pine
  branch in the alpine, or a wet rock on the shore. None sit fully in the
  open.
- Each zone's other egg is tucked **behind the landmark itself** — no
  twinkle, no cover; walk around behind the landmark to find it. A pixel
  coverage test confirms 27 of 28 silhouettes hide the egg completely; the
  open-lattice Eiffel Tower still covers ~75% of it.
- Path eggs twinkle every ~3 seconds; the twinkle strengthens within 250px
  and the egg peeks further out of cover within 120px.
- Collected zone eggs are remembered and never respawn.

See `LANDMARK_WORLD_DESIGN.md` for the M9–M10 milestones.

## Milestones delivered

| Milestone | What it adds |
| --- | --- |
| M0 | Clone scaffold, Worldwide Easter rebrand, purple swirl-egg favicon |
| M1 | Scattered wild eggs, ring spawning, walk-over pickup, mobile tap-to-collect |
| M2 | Dinosaurs removed everywhere; boxes only ever contain eggs; no death state |
| M3 | Boxes removed everywhere; eggs in the meadow are the only source |
| M4 | Box-free title composition, clean win screen, dead code removed, docs |
| M5 | Landmark zone grid, blended ground, Uluru + Stonehenge, hidden/path eggs |
| M6 | Nine more landmarks across park/city/water families, all eggs partially hidden |
| M7 | Desert/jungle/ruins family: nine more landmarks, 20 total, all eggs covered |
| M8 | Final eight landmarks — all 28 complete, alpine family added, all eggs covered |
| M9 | Zone-spot egg spawner: one egg hidden behind each landmark itself (walk behind it to find it) + one path egg per zone, collected spots never respawn, landmark nameplates with country, no landmark repeats until all 28 are seen |
| M10 | Landmark accuracy pass: all 28 redrawn to match the real monuments (Eiffel's curved legs/arch/lattice, Petra's Treasury, Angkor's lotus towers, etc.); environments matched to real surroundings (Eiffel/Buckingham/Colosseum moved to city plazas); city buildings on zone outskirts; per-silhouette egg-occlusion verified (27/28 fully hidden, Eiffel ~75%) |
| M10b | Revision pass: Sydney's billowing sails, flatter/wider Golden Gate, cake-tin Colosseum with open arena, broader Great Wall, bigger Christ statue; much denser background details in every environment (higher prop probabilities + a second accent detail on ~28% of tiles); refreshed screenshots |

## Files

- `index.html` — the entire game (markup, CSS, JavaScript, CONFIG)
- `BUILD_PLAN.md` — the plan and acceptance checklist
- `README.md` — this file

The original dinosaur game remains separately at
`C:\Users\elliot\repos\personal\dinosaur-easter`.
