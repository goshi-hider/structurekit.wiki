# Palettes and Roles

A **`Role`** says what a block is *for*; a **`Palette`** says which block that is. Write blueprints with roles and the
same blueprint becomes oak in plains, sandstone in deserts and blackstone in the Nether.

## Roles
`WALL`, `FLOOR`, `ROOF`, `ACCENT`, `PILLAR`, `BEAM`, `STAIR`, `SLAB`, `ROOF_STAIR`, `ROOF_SLAB`, `GLASS`, `GLASS_PANE`,
`DOOR`, `TRAPDOOR`, `FENCE`, `FENCE_GATE`, `LOW_WALL`, `LIGHT`, `FOUNDATION`, `PATH`, `SIGN`, `WALL_SIGN`.

Roles fall back when a palette does not define them: `FLOOR`, `ROOF`, `ACCENT`, `PILLAR` and `FOUNDATION` use `WALL`;
`BEAM` uses `PILLAR`; `ROOF_STAIR` uses `STAIR`; `ROOF_SLAB` uses `SLAB`; `GLASS_PANE` uses `GLASS`; `LOW_WALL` uses
`FENCE`; `PATH` uses `FLOOR`. Make your own with a fallback:

```java
static final Role GLOW = Role.custom("glow", Role.LIGHT);
```

## Built-in palettes (`Palettes`)
| Palette | Look |
|---|---|
| `VILLAGE_PLAINS` | oak and cobblestone |
| `VILLAGE_DESERT` | sandstone with jungle wood |
| `VILLAGE_SAVANNA` | acacia and cobblestone |
| `VILLAGE_SNOWY` | spruce and cobblestone |
| `VILLAGE_TAIGA` | spruce and mossy cobblestone |
| `STONE` | stone bricks, smooth stone floors |
| `RUIN` | `STONE` with mossy and cracked variants |
| `NETHER` | polished blackstone bricks, blackstone floors |

`VillageType.palette()` gives the matching village palette; [Pool Injection](Pool-Injection) uses it automatically.

## Your own palette

```java
public static final Palette MOSSY = Palette.builder(id("mossy"))
    .parent(Palettes.STONE)                                   // inherit everything not set here
    .put(Role.WALL, "minecraft:mossy_stone_bricks")
    .variant(Role.WALL, "minecraft:cracked_stone_bricks", 1)  // weighted variation, deterministic per cell
    .register();                                              // or build() if it is never saved by id
```

- `register()` makes the palette findable by id. A piece saved with a non-default palette stores the palette id, so
  palettes used that way must be registered.
- Variants are chosen per cell from the piece seed and position: the same piece always looks the same.
- Block properties written by the blueprint (stair `facing`, slab `type`, ...) are applied on top of the palette block.

## Choosing a palette
- `Blueprint.builder(...).palette(p)` sets the default.
- `allowPalettes(p1, p2, ...)` limits which palettes selection logic may use.
- Injection entries, structures, room themes and attachments each have a `palette(...)` option that overrides the
  default for what they place.
- `.nbt` templates use concrete blocks; map some of them to roles with `NbtOptions.role(...)` to follow palettes
  ([NBT Templates](NBT-Templates)).
