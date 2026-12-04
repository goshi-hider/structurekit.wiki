# StructureKit

A code-first structure library for **Minecraft 26.3 (Fabric)**, version **1.0.0**. Structures are defined in Java, or
loaded from structure block files (`.nbt`) when you prefer to build in game. No JSON, no data packs to keep in sync.

## Start here
1. [Getting Started](Getting-Started): add the dependency and put a house in every village in 5 minutes.
2. [Blueprints](Blueprints): the building block of everything else.
3. [The Rules](Rules-Threads-and-Compatibility): one rule you must follow (blueprints are pure functions).

## Make things
| I want to... | Read |
|---|---|
| build a structure in code | [Blueprints](Blueprints), [Palettes and Roles](Palettes-and-Roles) |
| use a structure I built in game | [NBT Templates](NBT-Templates) |
| add it to villages, outposts, bastions, trail ruins... | [Pool Injection](Pool-Injection) |
| make a brand-new structure with `/locate` support | [New Structures](New-Structures) |
| generate dungeons from rooms | [Room Themes](Room-Themes), [Presets](Presets) |
| age, randomise or fill chests in a structure | [Block Processors](Block-Processors) |
| add rooms to strongholds, mineshafts, pyramids... | [Attachments](Attachments), [Vanilla Structures](Vanilla-Structures) |
| react to generation (veto, cancel, decorate) | [Events](Events) |
| only generate somewhere / sometimes | [Conditions](Conditions) |

## Reference
[Registry and Saved Worlds](Registry-and-Saved-Worlds) · [Connectors](Connectors) · [Features](Features) ·
[Commands and Config](Commands-and-Config) · [Testing](Testing) · [FAQ](FAQ) · [Building and Publishing](Building-and-Publishing)

Public API lives in `dev.goshi.structurekit.api.*`. Anything in `...internal` may change in any release; do not use it.
