# Presets

Complete, original room themes with a preconfigured structure. Use them as they are, tweak the `StructureBuilder`, or
copy the class: they are written to be read.

| Preset | What |
|---|---|
| `DungeonSmall` | small underground dungeon, 8-16 rooms: entrance hall, corridors, prison cells, treasure, exactly one boss room |
| `StrongholdLike` | multi-level maze, 20-48 rooms: corridors, stairs, libraries, storerooms, loops, exactly one sealed gate chamber |
| `BastionLike` | Nether hubs joined by open bridges, 16-40 rooms: gatehouse, lava basins, hoglin stables, exactly one vault |

```java
StrongholdLike.structure(id("keep")).register();                                         // as is
DungeonSmall.structure(id("crypt")).placement(Placement.randomSpread(28, 8)).register(); // tweaked
Theme mine = BastionLike.theme(id("my_bastion"), MOSSY);                                  // only the theme, your palette
```

Each preset has `theme(id)`, `theme(id, palette)` and `structure(id)`. The room helpers they use are public in
`PresetRooms`: `room(id, palette, sx, sy, sz, doorFacings...)`, `doorway(...)`, `corridor(id, palette, length)`,
`stairs(id, palette, rise)` and `cap(...)`.
