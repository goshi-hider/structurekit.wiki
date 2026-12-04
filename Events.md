# Events

Fabric API events in `StructureKitEvents`. Register listeners during mod initialization.

| Event | Runs | Can |
|---|---|---|
| `ROOM_SELECTED` | for each candidate room or cap while a [theme](Room-Themes) layout is generated | veto (`return false`) |
| `STRUCTURE_GENERATED` | once per structure start, **any** structure (vanilla too), before any block is placed | `cancel()`, `addPiece(...)` |
| `PIECE_PLACED` | per StructureKit piece and chunk, after the piece's blocks are written | write blocks inside that chunk's part of the piece |

```java
// Veto rooms: no treasure in the first two steps of any theme
StructureKitEvents.ROOM_SELECTED.register(sel -> !(sel.tags().contains("treasure") && sel.depth() <= 2));

// Cancel half of all igloos, and add a house next to every structure start where there is room
StructureKitEvents.STRUCTURE_GENERATED.register(ctx -> {
    if (ctx.structureId().equals(VanillaStructures.IGLOO) && ctx.random(42).nextDouble() < 0.5) ctx.cancel();
    Box spot = new Box(ctx.bounds().maxX() + 2, ctx.bounds().minY(), ctx.bounds().minZ(),
            ctx.bounds().maxX() + 10, ctx.bounds().minY() + 9, ctx.bounds().minZ() + 8);
    if (ctx.isFree(spot)) ctx.addPiece(HOUSE, Rot.NONE, spot.minX(), spot.minY(), spot.minZ());
});

// Decorate: a carpet in the middle of every injected HOUSE
StructureKitEvents.PIECE_PLACED.register(ctx -> {
    if (ctx.source() == PieceSource.POOL_ELEMENT && ctx.blueprintId().equals(HOUSE.id())) {
        ctx.world().setBlock(ctx.x() + 4, ctx.y() + 1, ctx.z() + 4, BlockDef.of("minecraft:red_carpet"), false);
    }
});
```

## Details
- **`ROOM_SELECTED`** gets a `RoomSelection` (theme id, layout seed, blueprint, tags, rotation, bounds, depth, parent,
  rooms so far). The listener must be a pure function of it, or layouts stop being deterministic. If every start room
  is vetoed the layout becomes a fallback.
- **`STRUCTURE_GENERATED`** gets the structure id, dimension, chunk, bounds, the existing pieces (type, box, blueprint
  id) and a seed. `random(salt)` is deterministic. `addPiece(blueprint[, palette], rot, x, y, z)` needs a registered
  blueprint and must stay within 8 chunks of the start (`reach()`); `isFree(box)` checks overlap. Cancelling returns
  an empty start, so nothing generates.
- **`PIECE_PLACED`** gets the blueprint id, `source()` (`STRUCTURE`, `ATTACHMENT`, `POOL_ELEMENT`, `COMMAND`, `EVENT`),
  the structure/attachment/pool id where known, origin, rotation, mirror, seed, piece bounds, chunk box and a
  `world()` clipped to the chunk's part of the piece. It cannot cancel: a piece spans chunks generated at different times.

## Caveats
- `/locate` and eyes of ender only check whether a start *could* exist (they never run `generate`), so they can point
  at a start a listener cancels.
- Listeners run on worldgen threads: keep them thread-safe and deterministic. A listener that throws is logged once and
  skipped; generation continues.
