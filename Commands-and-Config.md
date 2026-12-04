# Commands and Config

## Debug commands
All under `/structurekit`, operator level. Rotations: `none`, `cw90`, `cw180`, `ccw90`; mirrors: `none`, `left_right`,
`front_back`. Long outputs go to the log.

| Command | Does |
|---|---|
| `place <blueprint> [rotation] [seed] [mirror]` | place a blueprint with its minimum corner at your feet |
| `place structure <id> [seed] [rotation]` | place a whole structure layout (ignores biome, height and conditions) |
| `place theme <id> [seed] [rotation]` | place a room theme layout |
| `preview <blueprint> [seed]` | ASCII layers and connectors |
| `info <blueprint>` | size, tags, palette, connectors, terrain options |
| `piecetest <blueprint> [rotation] [seed] [mirror]` | save/load round trip, then placement in shuffled chunk order |
| `list blueprints [tag]`, `list tags`, `list injections`, `list structures`, `list themes`, `list attachments`, `list processors` | registries |
| `dump pools [filter]` | template pools with weights, StructureKit entries and the mod that added each |
| `dump pieces` | piece types and boxes of the structures where you stand |
| `graph` | room graph of the last placed theme layout |
| `stats [reset]` | build/bake counts, cache hit rate, average write/layout/start times |
| `export <blueprint> [seed]` | write the blueprint as a vanilla `.nbt` template (only with `enableExport`) |

## Config
`config/structurekit.json`, created on first start; edit and restart.

```json
{ "disableInjections": false, "debugLogging": false, "retryBudget": 32, "enableExport": false }
```

| Key | Effect |
|---|---|
| `disableInjections` | skip every pool injection (kill switch) |
| `debugLogging` | verbose logs (injection decisions, layouts, ...) |
| `retryBudget` | default attempts per room layout |
| `enableExport` | allow `/structurekit export` (writes files into the world's `generated` folder) |

`StructureKit.config()` reads it from code; `Conditions.structureKitConfig(...)` uses it in conditions.
