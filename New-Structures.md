# New Structures

`StructureKit.structure(id)` registers a brand-new structure. Vanilla then handles placement, `/locate structure`,
`/place structure`, saving, structure spawns and structure tags.

```java
StructureKit.structure(id("ruined_tower"))
    .blueprint(TOWER)                                     // or .arrangement(...) or .theme(...)
    .biomeTags(Identifier.withDefaultNamespace("is_forest"))
    .placement(Placement.randomSpread(24, 8))
    .height(HeightRule.surface())
    .terrain(TerrainAdaptation.BEARD_THIN).avoidWater()
    .step(GenStep.SURFACE_STRUCTURES)
    .when(notPeaceful)
    .spawns(SpawnGroup.MONSTER, SpawnArea.STRUCTURE, s -> s.add("minecraft:skeleton", 10, 1, 2))
    .loot(LootHook.replace(LootTables.SIMPLE_DUNGEON, LootTables.of("minecraft:chests/ruined_portal")))
    .processors(Processors.mossify(0.2))
    .afterPiece(ctx -> { /* runs per piece and chunk */ })
    .afterStructure(ctx -> { /* runs once per structure */ })
    .register();
```

## Layout
| Method | Places |
|---|---|
| `blueprint(bp)` | one blueprint, turned randomly (`randomRotation(false)` to keep it canonical) |
| `arrangement(Arrangement)` | several blueprints at fixed offsets: `Arrangement.builder().add(bp, x, y, z[, rot[, palette]]).build()`; the whole group turns |
| `theme(Theme)` | a generated room layout ([Room Themes](Room-Themes)) |
| `palette(p)` | palette for all pieces |

## Where
| Method | Notes |
|---|---|
| `biomes(ids...)`, `biomeTags(tags...)`, `biomeFilter(predicate)`, `clearBiomes()` | required: at least one biome source |
| `dimensions(ids...)` | extra filter; the biomes already decide the dimension |
| `placement(Placement.randomSpread(spacing, separation))` | grid with jitter, in chunks; `.salt(n)`, `.frequency(f)`, `.triangular()` |
| `placement(Placement.concentricRings(distance, spread, count))` | stronghold-style rings; `.preferredBiomeTags(...)` |
| `when(condition)` | checked at the structure start ([Conditions](Conditions)) |

## Height (`HeightRule`)
`surface()`, `surface(offset)`, `oceanFloor()`, `fixedY(min, max)`, `belowSurface(minDepth, maxDepth)`,
`cavernFloor(min, max)`, `cavernCeiling(min, max)`, `netherFloor()`, `netherCeiling()`. `avoidWater()` rejects starts
where the surface is water.

## Terrain, step, spawns, loot
- `terrain(TerrainAdaptation.NONE / BURY / BEARD_THIN / BEARD_BOX / ENCAPSULATE)`: vanilla's terrain adaptation.
- `step(GenStep...)`: the decoration step the blocks are placed in (`SURFACE_STRUCTURES`, `UNDERGROUND_STRUCTURES`, ...).
- `spawns(group, SpawnArea.PIECE / STRUCTURE, list -> list.add(entity, weight, min, max))`; `clearSpawns()`.
- `loot(LootHook.replace(from, to))` or `loot(LootHook.all(table))` rewrites the loot tables of code-built containers.
- `processors(...)`: [Block Processors](Block-Processors) for every piece.
- `afterPiece` / `afterStructure` callbacks get the chunk's `BlockWorld`, the bounds and the placed pieces.

`register()` validates everything and names the structure and field in each error. Debug: `/structurekit list
structures`, `/structurekit place structure <id> [seed] [rotation]` (ignores biome, height and conditions).
