# Block Processors

A `BlockProcessor` changes blocks while a piece is written: aging, variety, loot. Each runs per block with a
deterministic roll from the piece seed and position, so chunk order never matters.

```java
.processors(
    Processors.mossify(0.2),                                         // cobblestone / stone bricks -> mossy
    Processors.crack(0.1),                                           // -> cracked variants
    Processors.decay(0.05),                                          // leaves blocks out; keeps the bottom layer, doors, containers, lights...
    Processors.swap("minecraft:torch", "minecraft:soul_torch", 1.0), // or swap(Map, chance)
    Processors.weighted("minecraft:blackstone", Map.of("minecraft:blackstone", 12, "minecraft:gilded_blackstone", 1)),
    Processors.lootFiller(LootTables.SIMPLE_DUNGEON, 0.5))           // gives empty chests and barrels a loot table
```

## Your own

```java
static final BlockProcessor NO_TORCHES = (ctx, block) -> block.id().equals("minecraft:torch") ? BlockDef.AIR : block;
```
Return the new block, the same block, or `null` to write nothing. Use `ctx.roll()` for randomness. Name it to reuse
anywhere (also from other mods): `Processors.register(id("no_torches"), NO_TORCHES)` and `Processors.ref(id(...))`.
`Processors.named(description, p)` gives readable log output.

## Where they apply
- [New Structures](New-Structures): `.processors(...)` for every piece.
- [Pool Injection](Pool-Injection): `o.blockProcessors(...)`, run before the pool's vanilla processor list.
- [Attachments](Attachments): `.processors(...)`.

A processor that throws is logged once and skipped. `/structurekit list processors` lists the named ones.
