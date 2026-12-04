# Getting Started

## Requirements
Minecraft 26.3, Fabric Loader 0.20.1+, Fabric API, Java 25, Loom.

## Add the dependency

```groovy
repositories {
    mavenLocal()   // or the Maven repository StructureKit is published to
}

dependencies {
    implementation "dev.goshi:structurekit:1.0.0"
    include "dev.goshi:structurekit:1.0.0"   // ship it inside your jar (jar-in-jar)
}
```

In `fabric.mod.json`:

```json
"depends": { "structurekit": ">=1.0.0" }
```

To get the library into `mavenLocal()`, run `./gradlew :structurekit:publishToMavenLocal` in the StructureKit repository
(see [Building and Publishing](Building-and-Publishing)).

## A house in every village (5 minutes)

**1. The blueprint.** Coordinates are local to the piece; y = 0 is the floor; the door faces north (build everything in
this "canonical" orientation, rotation is automatic).

```java
public final class CozyHouse {
    public static final Blueprint BLUEPRINT = Blueprint.builder(Identifier.fromNamespaceAndPath("mymod", "cozy_house"), 9, 10, 9)
            .palette(Palettes.VILLAGE_PLAINS)               // roles below become oak, cobblestone, ... (per village)
            .tags("houses")
            .foundation(Role.FOUNDATION, 6).clearAbove(1)   // fill down to the ground, clear grass above
            .floor(0, 0, 0, 8, 8, Role.FLOOR)
            .clear(1, 1, 1, 7, 3, 7)
            .walls(0, 1, 0, 8, 4, 8, Role.WALL)
            .roof(RoofStyle.GABLED, 0, 5, 0, 8, 8, Role.WALL)
            .door(4, 1, 0, Facing.NORTH)
            .window(2, 2, 8, 3, 3, 8)
            .chest(1, 1, 6, Facing.EAST, LootTables.VILLAGE_HOUSE)
            .bed(6, 1, 5, Facing.SOUTH, "red")
            .lantern(4, 3, 4, true)
            .connector("entrance", ConnectorType.DOOR, 4, 1, 0, Facing.NORTH, 1, 2)   // where the street meets the door
            .build();
}
```

**2. Register and inject it** in your `ModInitializer`:

```java
@Override
public void onInitialize() {
    StructureKit.registerBlueprint(CozyHouse.BLUEPRINT);
    StructureKit.inject(Identifier.fromNamespaceAndPath("mymod", "cozy_houses"))
            .into(VillagePools.houses(VillageType.ALL))   // plains, desert, savanna, snowy, taiga
            .add(CozyHouse.BLUEPRINT, 4)                  // weight 4 (vanilla houses use 1-4)
            .register();
}
```

**3. Try it** in a new world (as operator):

| Command | What you see |
|---|---|
| `/structurekit place mymod:cozy_house` | the house at your feet; add `cw90`, a seed and `left_right` to rotate/mirror |
| `/structurekit preview mymod:cozy_house` | the house layer by layer in chat |
| `/locate structure minecraft:village_desert` | a desert village; your house is there, in sandstone |
| `/structurekit dump pools village/desert/houses` | the pool entries in the log, yours included |

Prefer to build in game? Save the house with a structure block and see [NBT Templates](NBT-Templates): the same
injection works with `NbtBlueprints.builder(id)`.

## Next
- [Blueprints](Blueprints) for every builder method.
- [Rules, Threads, Compatibility](Rules-Threads-and-Compatibility) before writing your own build code.
- The example mod (`structurekit-example` in the repository) uses every feature; read it as a cookbook.
