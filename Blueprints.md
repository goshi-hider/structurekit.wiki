# Blueprints

A `Blueprint` is one structure piece: a fixed-size box of blocks, built by code (or loaded from a file, see
[NBT Templates](NBT-Templates)). Everything else in StructureKit (injection, structures, rooms, attachments) places
blueprints.

```java
static Identifier id(String path) { return Identifier.fromNamespaceAndPath("mymod", path); }

public static final Blueprint HOUSE = Blueprint.builder(id("house"), 9, 10, 9)   // width (x), height (y), depth (z)
    .palette(Palettes.VILLAGE_PLAINS)              // default palette
    .tags("houses", "village")
    .foundation(Role.FOUNDATION, 6).clearAbove(1)  // terrain handling
    .floor(0, 0, 0, 8, 8, Role.FLOOR)
    .clear(1, 1, 1, 7, 3, 7)
    .walls(0, 1, 0, 8, 4, 8, Role.WALL)
    .roof(RoofStyle.GABLED, 0, 5, 0, 8, 8, Role.WALL)
    .door(4, 1, 0, Facing.NORTH)
    .window(2, 2, 8, 3, 3, 8)
    .chest(1, 1, 6, Facing.EAST, LootTables.VILLAGE_HOUSE)
    .bed(6, 1, 5, Facing.SOUTH, "red")
    .lantern(4, 3, 4, true)
    .connector("entrance", ConnectorType.DOOR, 4, 1, 0, Facing.NORTH, 1, 2)
    .build();
```

## Coordinates and orientation
- Local coordinates run `0..size-1` on each axis; y = 0 is the lowest layer. Sizes are 1 to 256 per axis, at most
  4,000,000 cells.
- Build in **canonical orientation**: decide where "north" is and stay with it. Rotation (`Rot`) and mirroring
  (`Mirror`) are applied afterwards and fix `facing`, `axis`, `hinge`, `rotation`, stair `shape`, fence/wall/pane
  connections and the like.
- `build()` runs all steps once to validate them. Errors (out of bounds, unknown block ids, unknown feature ids,
  invalid connectors) are thrown at mod init, naming the blueprint.

## Blocks: roles or concrete blocks
Every method takes a `BlockSource`:
- a **`Role`** such as `Role.WALL` is resolved through the palette the piece is placed with (see
  [Palettes and Roles](Palettes-and-Roles)); one blueprint then fits every village;
- a **`BlockDef`** is a concrete block: `BlockDef.of("minecraft:oak_stairs", "facing", "north")` or
  `BlockDef.of("minecraft:oak_stairs[facing=north]")`.

## Builder methods

| Group | Methods |
|---|---|
| Single blocks | `set`, `slab`, `torch`, `wallTorch`, `lantern`, `ladder` |
| Boxes and lines | `fill`, `clear` (air), `shell`, `hollowBox`, `walls`, `floor`, `ceiling`, `pillar`, `beam`, `line`, `fence`, `lowWall` |
| Stairs | `stairs`, `stairsUpsideDown`, `stairRun` |
| Openings | `door`, `window`, `windowRow`, `arch` |
| Roofs | `roof(RoofStyle.GABLED / HIPPED / FLAT, ...)`, `shedRoof` |
| Shapes | `sphere`, `dome`, `cylinder` |
| Furniture | `bed`, `sign`, `wallSign`, `banner`, `wallBanner` |
| Containers and mobs | `chest`, `barrel` (with a loot table), `spawner`, `mob` |
| Layout helpers | `layer` (ASCII), `each`, `repeat`, `custom`, `feature` |
| Piece settings | `palette`, `allowPalettes`, `tags`, `connector`, `foundation`, `clearAbove`, `bury`, `liquid` |

Facing conventions: stairs face the direction they **ascend towards**; ladders, wall torches and wall signs face
**away from their wall**; a bed's foot is at the given cell and its head one block towards `facing`.

## ASCII layers

```java
.layer(0, Map.of('#', Role.WALL, 'D', Role.DOOR), "#####", "#...#", "#####")
```
Row `i` is z = `i`, character `j` is x = `j`. `.` is air, a space leaves the cell untouched, any other character must
be in the legend.

## Free-form code

```java
.each(List.of(1, 3), (ctx, x) -> ctx.set(x, 1, 1, Role.LIGHT))
.custom(ctx -> {
    if (ctx.hash(2, 1, 1, 7) % 2 == 0) ctx.set(2, 1, 1, BlockDef.of("minecraft:flower_pot"));
})
```
`BuildContext` gives `set`, `setWith` (with property overrides), `air`, `get`, `resolve`, `hash`, `random`,
`blockEntity`, `entity`, `withOffset`, `sizeX/Y/Z`, `palette`, `seed`. **Use only `hash` and `random` for variation**;
see [Rules](Rules-Threads-and-Compatibility).

## Written, air and untouched cells
- A cell you never write keeps whatever the world has (terrain, water).
- `clear`/air writes explicit air and carves terrain.
- `clearAbove(n)` airs the unwritten cells of the whole box plus `n` blocks above it (no grass inside houses).
- `foundation(role, maxDepth)` fills downward under the footprint until solid ground; `bury(depth)` sinks the piece;
  `liquid(LiquidMode.WATERLOG)` waterlogs blocks that land in water instead of carving it out.

## Baking and placing yourself
`blueprint.bake(seed, palette, rot, mirror)` returns the final `BakedBlueprint` (cached), with `blockAt`,
`blockEntityAt`, `entities`, `connectors`. `BlueprintPlacer.place(world, baked, x, y, z, clipBox)` writes it into any
`BlockWorld`, clipped to a box: this is what worldgen does per chunk, and what [Testing](Testing) uses.
