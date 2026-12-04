# Conditions

A `Condition` decides whether something generates. Use them on injections, entries, structures and attachments.

```java
Condition notPeaceful = Conditions.register(id("not_peaceful"), Conditions.difficultyAtLeast(Difficulty.EASY));
Condition cold = Conditions.anyOf(
        Conditions.biomeTag(Identifier.withDefaultNamespace("is_taiga")),
        Conditions.villageVariant(VillageType.SNOWY));
```

## Built-ins (`Conditions`)
| Condition | True when |
|---|---|
| `biome(ids...)`, `biomeTag(tags...)` | the biome at the position matches |
| `dimension(ids...)` (`OVERWORLD`, `THE_NETHER`, `THE_END`) | in one of the dimensions |
| `villageVariant(types...)` | the village pool belongs to one of the variants |
| `yBetween(min, max)` | the position's y is in range |
| `difficulty(...)`, `difficultyAtLeast(d)` | the world difficulty matches |
| `modLoaded(modId)` | another mod is installed |
| `configFlag(name, BooleanSupplier)`, `structureKitConfig(name, Predicate<StructureKitConfig>)` | your own config flag / a StructureKit config value |
| `chance(p)`, `chance(p, salt)` | random, but deterministic for the same world seed and position |
| `always()`, `never()` | constants |
| `allOf`, `anyOf`, `not`, `named(description, c)` | combinators; `named` gives readable log output |

A condition is also just a lambda over `ConditionContext`. `Conditions.register(id, c)` names one;
`Conditions.ref(id)` uses a named one, even from another mod and even before it is registered.

## Three-valued evaluation
Facts are not all available at every moment: while pools load there is no biome yet. A condition that needs a missing
fact is **unknown**, not false: the entry is kept and checked again later (when the piece is placed). A condition that
throws counts as **false** (and is logged once). `Conditions.evaluate(c, ctx)` returns `TRUE`, `FALSE` or `UNKNOWN`.
