# Room Themes

A `Theme` generates a layout of rooms (dungeons, crypts, catacombs) from a set of blueprints and rules.

```java
import static dev.goshi.structurekit.api.room.RoomRules.*;

Theme dungeon = Theme.builder(id("dungeon"))
    .start(ENTRANCE)
    .room(CORRIDOR, weight(6), tags("corridor"))
    .room(TREASURE, weight(1), tags("treasure"), max(2))
    .room(BOSS, tags("boss"))
    .required(tag("boss"), exactly(1))
    .rooms(12, 30).maxDepth(12).maxBranching(3).verticalRange(-8, 8).allowLoops()
    .capDeadEnds(CAP)
    .build();
StructureKit.registerTheme(dungeon);
StructureKit.structure(id("dungeon")).theme(dungeon)
    .step(GenStep.UNDERGROUND_STRUCTURES).height(HeightRule.fixedY(-30, 4)).register();
```

## Rooms
- Every room is a blueprint with at least one [connector](Connectors). Rooms join only through compatible connectors
  and never overlap.
- Room options (`RoomRules`): `weight(n)`, `tags(...)`, `min(n)`, `max(n)`, `palette(p)`.
- `start(...)` is the first room (several: weighted choice); `capDeadEnds(...)` seals open connectors where a cap fits.

## Rules
| Builder method | Rule |
|---|---|
| `rooms(min, max)` | total room count |
| `required(tag("boss"), exactly(1))` | tag counts: `exactly`, `atLeast`, `atMost`, `between` |
| `maxDepth(n)`, `maxBranching(n)` | graph shape |
| `verticalRange(minDy, maxDy)`, `maxRadius(r)` | spatial limits |
| `allowLoops()` | connect neighbouring open connectors into loops |
| `retryBudget(n)`, `palette(p)` | attempts per layout, palette for all rooms |

## Determinism and fallback
The layout is a pure function of (theme, seed). Attempts are retried with derived seeds; the first one that meets every
rule wins. If none does, the best attempt is used, marked **fallback**, and logged once. Look at it with
`/structurekit place theme <id> [seed]` then `/structurekit graph`.

`StructureKit.generateLayout(theme, seed)` returns the `RoomLayout` without placing anything (tests, tools). Rooms can
be vetoed during generation with the `ROOM_SELECTED` [event](Events).
