# Vanilla Structures

Which vanilla structures can I extend, and how?

Checked against Minecraft 26.3's own data (`data/minecraft/worldgen/structure/*.json`, structure type of each entry) and
its registered piece types. Two methods exist:

- **[Pool Injection](Pool-Injection)** (`StructureKit.inject`): for **jigsaw** structures. Your blueprint becomes an entry of a vanilla
  template pool and vanilla's jigsaw assembler places it like any vanilla piece (it connects to streets/corridors,
  counts for `/locate`, follows the pool's processors). This is the best integration there is.
- **[Attachments](Attachments)** (`StructureKit.attach`): for everything else. Your blueprint is added next to (or into the wall of) a
  structure when its start is generated. Vanilla's layout does not know about it. See "Attachment limits" below.

Any structure can also be **cancelled or extended** from code with the `STRUCTURE_GENERATED` [event](Events).

## Jigsaw structures: pool injection

| Structure id(s) | Helper | Notes |
|---|---|---|
| `village_plains`, `village_desert`, `village_savanna`, `village_snowy`, `village_taiga` | `VillagePools.houses(VillageType...)`, `VillagePools.zombieHouses(...)`, `VillagePools.allHousesIncludingZombie()` | Each variant uses its own built-in palette automatically. Put a connector on the door cell at y = 1. |
| `pillager_outpost` | `OutpostPools.features()` | Pieces stand on a feature plate (bottom-centre). |
| `bastion_remnant` | `Pools.of("minecraft:<pool>", "<jigsaw name>")` | Find pool ids with `/structurekit dump pools bastion`. |
| `ancient_city` | `Pools.of(...)` | `/structurekit dump pools ancient_city` |
| `trail_ruins` | `Pools.of(...)` | `/structurekit dump pools trail_ruins` |
| `trial_chambers` | `Pools.of(...)` | `/structurekit dump pools trial_chambers` |
| `abandoned_camp_*` (18 biome variants, new in 26.3) | `Pools.of(...)` | `/structurekit dump pools abandoned_camp` |

For `Pools.of`, the jigsaw name is the `name` your blueprint's connector should match on the vanilla jigsaw it attaches
to; `dump pools` writes every element (with weights) to the log so you can find matching pieces.

## Other structures: attachments

| Structure id(s) (`VanillaStructures`) | Suggested anchor | Piece types (`VanillaPieces`) |
|---|---|---|
| `stronghold` | `Anchor.piece(...)` (opens through a wall) | `STRONGHOLD_STRAIGHT` (`shs`), `STRONGHOLD_CHEST_CORRIDOR`, `STRONGHOLD_FIVE_CROSSING`, `STRONGHOLD_LIBRARY`, ... |
| `mineshaft`, `mineshaft_mesa` (`mineshafts()`) | `Anchor.openPiece(-1, ...)` (tunnels have no wall at their box edge) | `MINESHAFT_CORRIDOR` (`mscorridor`), `MINESHAFT_CROSSING`, `MINESHAFT_ROOM`, `MINESHAFT_STAIRS` |
| `fortress` | `Anchor.piece(...)` | `FORTRESS_BRIDGE_STRAIGHT` (`nebs`), `FORTRESS_CASTLE_SMALL_CORRIDOR`, `FORTRESS_ROOM_CROSSING`, ... |
| `monument` | `Anchor.piece(...)` (underwater: use a blueprint that handles water) | `MONUMENT_BUILDING`, `MONUMENT_SIMPLE_ROOM`, `MONUMENT_CORE_ROOM` |
| `mansion` | `Anchor.besideOnSurface(gap)` or `piece(WOODLAND_MANSION)` | `WOODLAND_MANSION` (`wmp`, every mansion piece) |
| `end_city` | `Anchor.piece(END_CITY)` or `onTop()` | `END_CITY` (`ecp`, every end city piece) |
| `desert_pyramid`, `jungle_pyramid`, `swamp_hut`, `igloo` | `besideOnSurface(gap)`, `onTop()` | single piece each |
| `shipwreck`, `shipwreck_beached`, `ocean_ruin_cold`, `ocean_ruin_warm` | `besideAtBase(gap)` | single piece / few pieces |
| `ruined_portal*` (7 variants, `ruinedPortals()`) | `besideOnSurface(gap)` | `RUINED_PORTAL` |
| `nether_fossil`, `buried_treasure` | `besideAtBase(gap)` | single piece |

`/structurekit dump pieces` (standing inside a structure) lists the piece types and boxes of every structure at your
position, which is the quickest way to pick an anchor.

## Attachment limits
- **Not part of the layout.** Vanilla never routes corridors around or through an attachment; an attached room is a
  dead end that opens into one host piece.
- **No interior check.** Only boxes are checked. The doorway replaces one wall layer of the host, but nothing checks
  what is behind it (a torch, a chest, a cave).
- **New starts only.** Structures generated before the attachment existed never get it. `/locate` is unchanged.
- **Boxes, not shapes.** `beside*` and `onTop` use the structure's bounding box, not its visible outline.
- **Removing StructureKit** drops the attached pieces' data (vanilla logs "Unknown structure piece id" and keeps the
  rest of the structure); blocks already placed stay.

## Why not inject everything?
Only jigsaw structures read template pools. The others (strongholds, mineshafts, fortresses, monuments, mansions, end
cities and the single-piece ones) are assembled by hard-coded Java piece classes, so there is no pool to add to. The
alternatives would be replacing those classes with mixins (fragile, conflicts with other mods) or attachments; StructureKit
uses one small mixin at the end of `Structure.generate` and attachments on top of it.
