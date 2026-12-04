# Testing

Blueprints do not need a running game: bake them and check the result in a plain JUnit test. Minecraft classes are on
your test classpath with Loom; nothing needs bootstrapping.

## Check blocks directly

```java
BakedBlueprint b = HOUSE.bake(1, Palettes.VILLAGE_DESERT, Rot.CW_90, Mirror.NONE);
assertEquals("minecraft:sandstone", b.blockAt(0, 1, 0).id());
int[] door = Blueprint.transformCell(9, 9, 4, 1, 0, Rot.CW_90, Mirror.NONE);   // where canonical (4,1,0) ends up
assertTrue(b.blockAt(door[0], door[1], door[2]).id().endsWith("_door"));
```

`bake` also gives `blockEntityAt`, `entities()`, `connectors()` and `writtenCells()`.

## Check placement and determinism
Implement `BlockWorld` over a map and place with `BlueprintPlacer`, the same code worldgen uses:

```java
static final class TinyWorld implements BlockWorld {
    final Map<String, BlockDef> blocks = new HashMap<>();
    @Override public int minY() { return -64; }
    @Override public int maxYExclusive() { return 320; }
    @Override public boolean isAir(int x, int y, int z) { return !blocks.containsKey(x + "," + y + "," + z) || blocks.get(x + "," + y + "," + z).isAir(); }
    @Override public boolean isLiquid(int x, int y, int z) { return false; }
    @Override public boolean isSolidGround(int x, int y, int z) { return y < 0; }
    @Override public void setBlock(int x, int y, int z, BlockDef def, boolean waterlog) { blocks.put(x + "," + y + "," + z, def); }
    @Override public void setBlockEntity(int x, int y, int z, BlockEntityData data, long lootSeed) { }
    @Override public void addEntity(EntitySpec spec, double x, double y, double z, float yaw) { }
}

@Test
void houseIsTheSameWhetherPlacedAtOnceOrChunkByChunk() {
    BakedBlueprint baked = HOUSE.bake(123, Palettes.VILLAGE_DESERT, Rot.CW_90, Mirror.NONE);
    TinyWorld once = new TinyWorld();
    BlueprintPlacer.place(once, baked, 5, 0, 5, new Box(-100, -64, -100, 100, 319, 100));
    TinyWorld chunked = new TinyWorld();
    for (int cx = 0; cx <= 16; cx += 16)
        for (int cz = 0; cz <= 16; cz += 16)
            BlueprintPlacer.place(chunked, baked, 5, 0, 5, new Box(cx, -64, cz, cx + 15, 319, cz + 15));
    assertEquals(once.blocks, chunked.blocks);
}
```

If this test fails for your blueprint, the build code is not a pure function of its inputs
([Rules](Rules-Threads-and-Compatibility)).

## Other things you can test without a game
- Room layouts: `StructureKit.generateLayout(theme, seed)`; check room counts and tags over many seeds.
- Validation: `build()` and `register()` throw for invalid input; `assertThrows(BlueprintException.class, ...)`.
- `.nbt` templates: `NbtBlueprints.builder(id, inputStream, options)` reads a file from your test resources.

## In game
`/structurekit piecetest <blueprint>` runs the save/load round trip and a shuffled-chunk placement on the server;
`/structurekit stats` shows timings.
