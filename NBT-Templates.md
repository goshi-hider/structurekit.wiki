# NBT Templates

Build in game, save with a structure block, use the file as a blueprint. The code-first way keeps working; both kinds
of blueprint are interchangeable everywhere.

## 1. Save the structure
1. Get a structure block (`/give @s minecraft:structure_block`), set it to **Save**, give it a name such as
   `mymod:cabin`, size the box around your build and press **Save**.
2. The file is written to your world folder: `saves/<world>/generated/mymod/structure/cabin.nbt`.
3. Optional: put **structure void** blocks where the template should leave the world untouched (they are not saved);
   everything else in the box, air included, is saved.

## 2. Put it in your mod
Copy the file to:

```
src/main/resources/data/<namespace>/structurekit/<path>.nbt
```

The blueprint id names the file: `mymod:cabin` reads `data/mymod/structurekit/cabin.nbt`, `mymod:houses/cabin` reads
`data/mymod/structurekit/houses/cabin.nbt`. (`NbtBlueprints.resourcePath(id)` returns the exact path.)

## 3. Load it

```java
Blueprint cabin = NbtBlueprints.builder(id("houses/cabin"))      // a normal BlueprintBuilder
        .tags("houses")
        .connector("door", ConnectorType.DOOR, 3, 1, 0, Facing.NORTH, 1, 2)
        .build();
StructureKit.registerBlueprint(cabin);
```

Then use it like any blueprint: `/structurekit place mymod:houses/cabin`, [Pool Injection](Pool-Injection),
[New Structures](New-Structures), [Room Themes](Room-Themes), [Attachments](Attachments).

Shortcuts:
- `NbtBlueprints.load(id)`: builder plus `build()`, not registered.
- `NbtBlueprints.registerAll("mymod")`: registers every `.nbt` under `data/mymod/structurekit/` (ids follow the file
  paths, tag `nbt`). Good for many decorations without connectors.

The builder is a full `BlueprintBuilder`: the template is its first step, anything you add afterwards (connectors,
`foundation`, `clearAbove`, extra blocks, `custom` code) runs after it.

## What gets imported

| In the file | In the blueprint |
|---|---|
| blocks and their properties | the same blocks; rotation and mirroring fix facing, axis, shapes, ... |
| block entity data (chest items, sign text, banners, spawners, ...) | kept and loaded like vanilla does; a `LootTable` gets a deterministic seed |
| entities (item frames, paintings, armor stands, mobs, ...) | spawned with their data, new UUID, facing turned with the piece |
| air | written (carves terrain inside the box); `ignoreAir()` to skip it |
| structure void | not in the file, so the cell is left untouched |
| jigsaw blocks | replaced by their "turns into" block (`final_state`, default air), as vanilla does |
| several palettes (like shipwrecks) | one picked per piece seed, or a fixed one with `palette(i)` |
| file from an older Minecraft version | upgraded with the game's data fixer when loaded (logged) |

## Options

```java
NbtOptions options = NbtOptions.DEFAULT
        .ignoreAir()                                   // keep the world where the template has air
        .withoutEntities()                             // drop item frames, mobs, ...
        .withoutBlockEntities()                        // drop chest contents, sign text, ...
        .palette(0)                                    // fixed palette of a multi-palette file
        .role("minecraft:oak_planks", Role.WALL)       // follow the placement palette instead
        .role("minecraft:oak_stairs", Role.ROOF_STAIR);
Blueprint well = NbtBlueprints.builder(id("well"), options).build();
```

`role(blockId, role)` is how one saved build fits all five village types: every `oak_planks` becomes the palette's
`WALL` (sandstone in deserts, spruce in taigas, ...) while the saved properties (facing, half, axis) are kept. The
example mod's `WishingWell` does exactly this.

## Rules and limits
- Files are read **once, during mod initialization**, from your mod's jar. Data packs cannot replace them (if you
  want data-pack templates, that is vanilla's jigsaw system).
- Size limits are those of blueprints (256 per axis); structure blocks save at most 48 per axis anyway.
- Positions inside the file must be inside its `size`; entities outside are skipped with a warning.
- `LootHook`s ([New Structures](New-Structures)) rewrite loot tables of code-built chests only; a loot table stored
  inside a template's chest data is used as saved.
- `/structurekit export <blueprint>` (debug, see [Commands and Config](Commands-and-Config)) goes the other way and
  writes any blueprint as an `.nbt` file.
