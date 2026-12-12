# Worldwide Easter — Landmark World Design

> **Status:** **M10 visual polish done** — all 28 landmarks redrawn to
> resemble the real monuments (Eiffel's curved legs, arch and lattice shaft;
> Petra's two-storey Treasury with tholos and urn; El Castillo's nine tiers
> and summit temple; Angkor Wat's five lotus-bud towers and moat; the Taj
> Mahal's onion dome and chattris; the Parthenon above Athens; and more).
> Environments now match real-world surroundings: Eiffel/Buckingham/Colosseum
> moved from park/ruins to **city plazas**, and city zones grow Haussmann-
> style buildings on their outskirts while the monument plaza stays open.
> Behind-egg hiding is verified per silhouette by a pixel-coverage test:
> **27/28 landmarks fully occlude the egg**; the open-lattice Eiffel Tower
> covers ~75%. `screenshots/NN-*.jpg` holds the refreshed set of 28 shots.

The endless meadow becomes an endless *world*: procedurally placed landmark
dioramas — Uluru in a red desert, Stonehenge in a green field, the Sydney Opera
House on its harbour — blending smoothly into each other as the boy travels.
Path eggs are tucked semi-hidden behind cover props with a gentle twinkle so
they are discoverable without becoming a pixel hunt; each zone's other egg is
hidden behind the landmark itself and rewards exploring around the back.

Source: `index.html` in this folder (single file, no dependencies). The original
`dinosaur-easter` game is unaffected.

---

## 1. World structure

### Landmark zones

- The world is divided into a square grid of **zone cells** (default
  `LANDMARK_ZONE_SIZE = 1800` world pixels).
- Each cell gets **one landmark**, chosen by a deterministic hash of its cell
  coordinates from the 28-landmark list. Same coordinates → same landmark,
  forever: the world remembers.
- Landmarks sit near the cell centre with a small deterministic jitter, so
  they never overlap and never sit on a hard grid seam.
- A simple shuffle-bag per 5×5 cell region prevents the same landmark from
  appearing twice in a row.
- Zones only exist procedurally: a zone's art and props are generated when its
  cell comes within ~1.5 screens of the camera, and cached in a small LRU so
  the world stays cheap while still remembering nearby layout.

### Blending between environments

- Ground is still drawn in 128px tiles, but each tile's colour is a
  **smooth mix of the nearest zones**:
  - every landmark has a ground palette (2–3 greens/sands/snows),
  - a zone's palette has full strength inside ~900px of its centre,
  - it fades out over ~500px (`LANDMARK_BLEND`),
  - a tile sums the weighted palettes of the 3–4 nearest zones and fills with
    the blended colour, so desert fades into grass with no border line.
- Tile decorations (flowers, pebbles, tufts, cacti, shells, cherry petals…)
  come from the **dominant** zone at that tile, with a few transition props
  (hedges, boulders, driftwood, dry grass) sprinkled on zone borders to mask
  the seams.
- Water zones (harbours, bays, tidal flats) draw a soft water strip whose
  edge also blends by zone weight.

---

## 2. The 28 landmarks and their environments

Ground rendering reuses environment families; each landmark's art and accent
props are unique.

| # | Landmark | Environment family | Signature scene |
| --- | --- | --- | --- |
| 1 | Angkor Wat | Jungle / ruins | Mossy stone towers, palms, vines |
| 2 | Sydney Opera House | Harbour | White shell roofs, water strip, skyline |
| 3 | Eiffel Tower | City park | Lawns, plane trees, wrought tower |
| 4 | Taj Mahal | Formal garden | Reflecting pool, hedged paths |
| 5 | Machu Picchu | Highland terraces | Green terraces, mountain mist |
| 6 | Great Wall of China | Rolling hills | Wall snaking over hills, watchtower |
| 7 | Mont-Saint-Michel | Tidal flats | Abbey on a rock, water, causeway |
| 8 | The Acropolis | Mediterranean hill | Rocky hill, olive trees, columns |
| 9 | Brandenburg Gate | City square | Gate, plaza, trees |
| 10 | Easter Island | Volcanic coast | Moai row, ocean edge, grass |
| 11 | Golden Gate Bridge | Bay | Bridge span, water, headlands |
| 12 | Neuschwanstein Castle | Alpine lake | Castle on hill, forest, lake |
| 13 | Leaning Tower of Pisa | Italian lawn | Tower, lawn, cypress |
| 14 | Great Pyramid of Giza | Desert | Pyramid, dunes, small sphinx stone |
| 15 | Victoria Falls | River / rainforest | Waterfall, mist, lush bank |
| 16 | Buckingham Palace | London park | Palace facade, flower beds |
| 17 | Sagrada Família | Barcelona city | Basilica spires, palms |
| 18 | Christ the Redeemer | Tropical mountain | Statue on peak, forest, distant city |
| 19 | Blue Mosque | Mosque garden | Domes, minarets, courtyard |
| 20 | The Colosseum | Roman ruins | Arena arches, cypress, rubble |
| 21 | The Grand Palace | Thai garden | Golden roofs, stupas, palms |
| 22 | Statue of Liberty | Island harbour | Statue, pedestal, water |
| 23 | Petra | Red-rock canyon | Carved facade, canyon walls |
| 24 | Stonehenge | Green field | Stone circle, dry grass tufts |
| 25 | Mount Fuji | Alpine | Snow-capped cone, cherry blossoms, lake |
| 26 | Potala Palace | Tibetan mountain | White/red palace, prayer flags |
| 27 | Uluru | Red desert | Monolith, spinifex tufts, red sand |
| 28 | Chichen Itzá | Jungle ruins | Step pyramid, palms, vines |

Art rules: flat vector, no outlines, 4–8 colours per landmark, drawn from
shared helpers (`drawWaterStrip`, `drawDune`, `drawPalm`, `drawCypress`,
`drawCherryTree`, `drawSkyline`, `drawPrayerFlags`, `drawRock`, …). Landmarks
are roughly 200–420px tall, depth-sorted with the player and eggs, and culled
when off-screen.

---

## 3. Hiding the eggs — cover spots + twinkle

### Cover spots

- Each landmark zone defines **3 deterministic hide spots** plus **1 open
  "path" egg** near the landmark's approach:
  - a hide spot is a cover prop (bush, rock, stone slab, fallen log, flower
    patch, tide pool, crate of ruins) with an egg tucked slightly behind it;
  - the cover is drawn **in front of the egg's lower third**, so the egg
    peeks out and stays at least ~60% visible;
  - one spot per zone sits in the open near the path, so every zone gives
    guaranteed progress.
- Hide-spot props are per-environment (e.g., a rock shadow at Uluru, a hedge
  at the Taj Mahal, a tide pool at Mont-Saint-Michel), and their positions are
  hashed from the zone so revisits match exactly.

### Twinkle and peek

- Every hidden egg has a twinkle phase: a small 4-point star pulses on it
  every ~3 seconds for ~0.4s.
- The twinkle **intensifies within 250px** of the boy (a warm-ish "you're
  close" cue) and is subtle at range.
- Within ~120px the egg **peeks** a few pixels further out of cover, so it
  can never become a frustrating search.
- Eggs keep their bright candy patterns — hiding comes from placement and
  cover, not from camouflaging them away.

### Fair-play rules

- At least 60% of every egg is always visible.
- One cover prop per egg, never stacked.
- No eggs behind a landmark's main silhouette or under HUD/UI.
- Water zones place eggs on shore or rocks only.
- Eggs never spawn on-screen; they appear with their zone, off-camera.

### Egg spawning rewiring

- The current `wildEggs` ring spawner is replaced by a **zone-spot spawner**:
  - eggs exist at zone spots in cells near the player;
  - a density manager keeps `EGG_DENSITY` (default 8) eggs alive near the
    boy by activating the nearest unfilled spots;
  - each zone holds one egg hidden **behind the landmark itself** (per-
    landmark offsets in `LANDMARK_HIDE`, no cover, no twinkle, no peek —
    the landmark's silhouette does all the hiding) and one easier path egg
    behind a cover prop;
  - collected spots are remembered per zone (`behind`/`path` flags), so
    eggs never respawn where you already found them;
  - landmarks are dealt from a shuffled 28-card deck, so no landmark repeats
    until all 28 have been seen, then the deck reshuffles;
  - because zones are deterministic once created, exploring new ground always
    uncovers new spots — the win is always reachable, and faster movement equals
    faster eggs.

---

## 4. CONFIG preview (new knobs)

```js
const CONFIG = {
  EGGS_TO_WIN:          12,    // unchanged win condition
  EGG_DENSITY:            8,   // fewer eggs kept active near the player
  EGG_PICKUP_RADIUS:     34,

  LANDMARK_ZONE_SIZE:   1800,  // one landmark per world cell
  LANDMARK_BLEND:        600,  // soft blend width between zones
  LANDMARK_CACHE:          6,  // nearby zones kept alive (later milestone)

  HIDE_SPOTS_PER_ZONE:     1, // one egg behind the landmark itself
  PATH_EGGS_PER_ZONE:      1, // guaranteed cover-hidden egg per landmark
  TWINKLE_INTERVAL:       3.0, // seconds between sparkles
  TWINKLE_RANGE:          250, // twinkle strengthens inside this radius
  PEEK_RANGE:             120, // egg peeks further from cover inside this

  PLAYER_SPEED:           220,
  EAT_ANIM_SECONDS:       0.6,
  VIEW_W: 960, VIEW_H: 640,
  MAX_DT: 0.05
};
```

---

## 5. Technical architecture

- **Zone registry** — a map of active cells:
  `{ cellX, cellY, landmarkId, centreX/Y, hideSpots[], pathSpot, collectedSpots }`.
- **Palette mixer** — per ground tile, sums the smoothstep-weighted palettes
  of the nearest zones and fills one blended colour.
- **Decoration picker** — per tile, deterministic hash chooses a prop from
  the dominant zone's decoration set.
- **Landmark sprites** — one small draw function per landmark
  (`drawLandmarkUluru(ctx, x, y)` etc.), sharing generic scenery helpers.
- **Depth sorting** — ground → zone props/landmarks → cover props with eggs
  peeking behind → player → particles/effects, all y-sorted like today.
- **Performance** — only tiles and zones touching the camera are processed;
  landmark art is vector shapes with no gradients; DPR stays capped at 2.
  Target: 60fps on a mid-range phone.
- **No collisions** — the boy can walk past/behind landmarks; the game stays
  about exploring, not maze navigation.

---

## 6. Implementation milestones

Each milestone leaves a runnable `index.html`.

### M5 — Pilot zones (framework + two landmarks) — **DONE**
Zone grid, deterministic assignment, palette blending, zone cache, and the
first two dioramas: **Uluru (red desert)** and **Stonehenge (green field)**.
One tucked egg and one easier-to-spot egg per zone, both partially hidden behind cover props, with basic twinkles.
**Run & test:** walk between a desert and a field — no hard seam; eggs tuck
behind a rock and a stone; twinkles pulse; 12-egg win still works.

### M6 — Landmark batch 1 (10) — **DONE**
City/park/water family: Eiffel Tower, Brandenburg Gate, Buckingham Palace,
Leaning Tower, Sydney Opera House, Golden Gate Bridge, Statue of Liberty,
Mont-Saint-Michel, Easter Island, Stonehenge (final pass).
**Run & test:** travel through several zones; each landmark is recognisable;
blending holds; no zone repeats adjacent.

### M7 — Landmark batch 2 (10) — **DONE**
Desert/jungle/ruins family: Great Pyramid, Petra, Angkor Wat, Chichen Itzá,
Machu Picchu, Colosseum, Acropolis, Victoria Falls, Blue Mosque, and the
finished Uluru pass.
**Run & test:** hide-spot props match each environment; water/falls zones
place eggs on shore; performance stays smooth.

### M8 — Landmark batch 3 (final 8) — **DONE**
Taj Mahal, Great Wall, Neuschwanstein, Mount Fuji, Potala Palace, Sagrada
Família, Christ the Redeemer, Grand Palace.
**Run & test:** all 28 landmarks can appear across a long walk; each has at
least one cover-hidden egg and one behind-the-landmark egg.

### M9 — Egg spawner + hide polish — **DONE**
The ring spawner is replaced by the zone-spot spawner: two fixed spots per
landmark zone — one egg tucked completely **behind the landmark's own
silhouette** (per-landmark offsets in `LANDMARK_HIDE`; no cover, twinkle, or
peek, so it can be fully invisible and is found by walking around behind the
landmark) plus one easier path egg behind a cover prop — with per-spot
collected memory, twinkle intensity ramp, peek behaviour, and a shuffled
28-landmark deck so no landmark repeats until all 28 have been seen.
**Run & test:** egg density stays near the target around the player; found
spots never respawn; a full 12-egg run plays naturally without dead zones.

### M10 — Landmark accuracy + environment pass — **DONE**
All 28 landmark draw functions rewritten to resemble the real monuments:
Eiffel's curved legs, decorative arch, two platforms and lattice shaft;
Brandenburg's paired Doric columns and quadriga; Buckingham's window rows and
Victoria Memorial; Petra's two-storey Treasury; Angkor Wat's five lotus-bud
towers and moat; El Castillo's nine tiers and summit temple; the Taj Mahal's
onion dome, chattris and cypress gardens; the Parthenon's colonnade above
Athens; Huayna Picchu behind Machu Picchu's terraces; and more.
Environments matched to real-world surroundings: **Eiffel and Buckingham
moved from park to city**, **Colosseum from ruins to city**, and city zones
now scatter Haussmann-style buildings on their outskirts (never within
~430px of the monument itself).
Behind-egg offsets re-tuned per silhouette (`LANDMARK_HIDE`) and verified by
a pixel-coverage test on the game canvas: **27/28 fully occluded**; the
open-lattice Eiffel Tower covers ~75% of its egg. All 28 in-world screenshots
refreshed under `screenshots/`.
**Revision pass (user feedback):** Sydney's shells are now wind-filled
spinnaker sails (billowing luff, hollow leech); Golden Gate's towers moved
wide apart with shorter heights and flatter cables; the Colosseum is a clean
elliptical "cake tin" with an open arena and only a small broken rim wedge;
the Great Wall is a broad crenellated band with large watchtowers; Christ
the Redeemer's statue roughly doubled in size (long robe, wide arms, small
head). Background decoration density raised ~50% in every environment,
then raised again with higher prop probabilities and a second accent
detail on ~28% of tiles.
All five changed silhouettes re-verified at full egg occlusion (Golden
Gate's towers widened to 28px to cover the last 1px slivers).
**Run & test:** zero console errors across a 90-zone traversal; `node
--check` passes; behind-egg pickup works; first 28 zones still unique;
~60fps measured on title and in-game.

---

## 7. Acceptance checklist (final)

- [ ] All 28 landmarks appear procedurally; revisiting coordinates shows the
      same landmark and the same hide spots.
- [ ] Each visible landmark shows a readable nameplate with its name and
      country.
- [ ] Environment borders blend with no visible hard lines over at least
      ~500px.
- [ ] Each zone's path egg is semi-hidden behind one cover prop, ≥60% visible,
      with a twinkle that strengthens within 250px and a peek within 120px.
- [ ] Each zone's other egg sits behind the landmark's own silhouette at its
      `LANDMARK_HIDE` offset — invisible from the front (no twinkle, no peek)
      and collectable by walking behind the landmark.
- [ ] One easier-to-spot (but still partially hidden) egg per zone guarantees progress; the full 12-egg win is
      reachable in a normal session.
- [ ] `EGG_DENSITY` is respected; collected spots never respawn.
- [ ] Title screen, HUD, mobile taps, restart, and mute all still work.
- [ ] `node --check` passes; zero console errors; smooth in the browser.

## 8. Future hooks (not in this pass)

- A soft "compass" hint (butterfly/arrow) if no egg is on-screen for ~8s.
- A collectible landmark stamp card in the HUD ("3/28 landmarks visited").
- Day/night tint per environment family.
- Optional gentle parallax clouds over the whole world.
