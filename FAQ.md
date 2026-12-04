# FAQ

**Why Java instead of JSON and `.nbt` files?**
Code can be reviewed, diffed, refactored, parameterised and tested. One blueprint covers every palette, rotation and
mirror; one injection covers all five village variants. There are no generated files to keep in sync.

**Do players need StructureKit installed?**
On the server, yes (it generates the world). StructureKit has no client code, but it registers entries in static
registries (structure piece types, a pool element type, a structure type), and Fabric API's registry sync may then
require clients to have it as well. Joining with a client that lacks it has **not been tested**; assume clients need it
(mods normally ship it with `include`, so they get it with your mod).

**Does it work on dedicated servers?**
Yes. The build fails if any module references client-only classes (`checkServerSafe`). Run `./gradlew :structurekit-testmod:runServer` on the `testmod` branch to try
one (accept the EULA in `run/eula.txt` first).

**My structure looks different every time I load the world / has seams at chunk borders.**
The blueprint is not a pure function of its inputs. Use `ctx.hash(...)` or `ctx.random()` instead of `java.util.Random`,
time or world state, and do not keep state between calls. See [Rules](Rules-Threads-and-Compatibility).

**Can I add to strongholds, mineshafts or fortresses?**
Not through pools (they are not jigsaw structures). Use attachments; see [Vanilla Structures](Vanilla-Structures) for each
structure and the limits.

**Two mods inject into the same village pool. Who wins?**
Both entries are added. Order is by priority, then injection id, never by mod load order; destructive operations run
before all additions; an identical entry is added only once. `/structurekit dump pools <filter>` shows the result and
which mod added what.

**I removed a mod that used StructureKit. Is my world broken?**
No. Pieces of its blueprints place nothing (one warning each) and keep their data, so re-adding the mod restores them in
chunks not generated yet. Blocks already placed stay.

**I removed StructureKit itself.**
Vanilla drops structure pieces of unknown types when it loads them (logged as errors) and keeps the rest of each
structure. Blocks already in the world stay. StructureKit content in chunks not generated yet is lost.

**I added a structure to an existing world but cannot find it.**
Structures only generate in new chunks. Explore further away, or use `/place structure <id>` to test.

**`/locate` sends me to a structure that is not there.**
A `STRUCTURE_GENERATED` listener (or a condition) cancelled it: `/locate` only checks whether a start *could* exist and
never runs the listeners. The example mod cancels ruined towers within 256 blocks of 0,0 on purpose.

**My room theme says "fallback".**
No attempt met every rule within the retry budget. Run `/structurekit graph` after `place theme` to see why; loosen the
counts, add rooms that fit more easily, or raise `retryBudget` (theme or config).

**How do I see what a vanilla structure is made of?**
Stand inside it and run `/structurekit dump pieces`: piece types and boxes go to the log, ready for `Anchor.piece(...)`.

**Can I build in game instead of in code?**
Yes: save the build with a structure block, copy the `.nbt` into `src/main/resources/data/<namespace>/structurekit/`
and load it with `NbtBlueprints.builder(id)`. See [NBT Templates](NBT-Templates).

**Can data packs replace my `.nbt` blueprints?**
No. They are read from your mod's jar during initialization, so a blueprint stays the same for the whole game.

**Can I get my blueprint as an `.nbt` file?**
For debugging: set `"enableExport": true`, then `/structurekit export <blueprint>`; `/place template <same id>` loads it.
Sign text, spawners and entities are not exported.

**Is generation slow?**
Blueprints are built once per seed and palette and cached; placement writes only the current chunk. `/structurekit stats`
shows build counts, cache hit rate and average times per chunk write, per layout and per structure start.
