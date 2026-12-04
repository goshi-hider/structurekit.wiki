# Pool Injection

Adds blueprints to the template pools of **jigsaw** structures: villages, pillager outposts, bastions, ancient cities,
trail ruins, trial chambers and abandoned camps. Vanilla's own assembler then places them like vanilla pieces
(connected to streets, counted by `/locate`, processed by the pool's processor list). Which structure supports what:
[Vanilla Structures](Vanilla-Structures).

```java
StructureKit.inject(id("houses"))
    .into(VillagePools.houses(VillageType.ALL))           // one or more PoolTargets
    .priority(0)                                          // lower runs first; ties by id
    .when(Conditions.villageVariant(VillageType.SNOWY))   // optional condition
    .add(HOUSE, 4, o -> o.villagerAt(3, 0, 3))            // weight 4, with entry options
    .register();
```

## Targets
| Helper | Pools |
|---|---|
| `VillagePools.houses(VillageType...)` / `houses(Collection)` | the house pools of the given variants |
| `VillagePools.zombieHouses(...)` | the abandoned (zombie) village house pools |
| `VillagePools.allHousesIncludingZombie()` | all 10 house pools |
| `OutpostPools.features()` | pillager outpost feature plates |
| `Pools.of("minecraft:<pool>", "<jigsaw name>")` | any pool (find ids with `/structurekit dump pools <filter>`) |

## Entry options (`EntryOptions`, the lambda in `add`)
| Option | Effect |
|---|---|
| `attach(name)` / `attachAt(x, y, z, facing)` | which connector (or cell) meets the parent's jigsaw; default: the first connector |
| `jigsawName(id)` | the jigsaw name your connector answers to (default from the target) |
| `palette(p)` | override the variant's palette |
| `processors(ProcessorChoice.INHERIT / NONE / of(id))`, `noProcessors()` | vanilla processor list (default: the pool's usual one) |
| `blockProcessors(...)` | StructureKit [Block Processors](Block-Processors), applied before vanilla's |
| `projection(Projection.RIGID / TERRAIN_MATCHING)` | how the piece follows terrain (default rigid) |
| `jigsaw(JigsawSpec)` | extra jigsaws so vanilla can attach children to your piece |
| `villagerAt(x, y, z)` | spawn a villager at that local position |
| `when(condition)` | a condition for this entry only |

Defaults: each village variant uses its own palette; zombie villages keep their zombie processors.

## Several mods, one pool
- Injections run by **priority, then id**, never by mod load order.
- All destructive operations run before all additions.
- An identical entry is added only once, even by two different mods.

## Destructive operations (opt-in)

```java
StructureKit.inject(id("fewer_small_houses"))
    .into(VillagePools.houses(VillageType.PLAINS))
    .setTemplateWeight(Identifier.withDefaultNamespace("village/plains/houses/plains_small_house_1"), 1)
    .register();
```
`removeTemplates(...)`, `setTemplateWeight(location, weight)` and `replaceTemplate(location, blueprint[, options])`
match vanilla or data-pack template locations and log a warning, because they can surprise other mods.

## How it works and how to turn it off
A `structurekit:blueprint` pool element is added while the game loads template pools from data packs (Fabric's
dynamic registry callbacks): no JSON, no datagen, works with data packs that edit the same pools. Conditions that
cannot be decided at pool load (biome, difficulty) are checked again when the piece is placed. Set
`"disableInjections": true` in the config to skip all injections ([Commands and Config](Commands-and-Config)).
