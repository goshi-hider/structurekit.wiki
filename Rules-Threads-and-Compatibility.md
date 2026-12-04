# Rules, Threads and Compatibility

## The one rule: blueprints are pure functions
A blueprint's build code may depend **only** on its `BuildContext` (size, palette, seed).

Why: Minecraft generates a structure chunk by chunk, on several threads, in any order, possibly after a restart.
StructureKit runs your blueprint again for every chunk a piece touches and after every world load, and saves only ids
and a seed. If the code gives different blocks the second time, you get seams at chunk borders.

| Do | Don't |
|---|---|
| `ctx.hash(x, y, z, salt)` (order independent) | `java.util.Random`, `Math.random()`, `ThreadLocalRandom` |
| `ctx.random()` (deterministic `SkRandom`) | time, world state, config read during the build |
| constants, the palette, the seed | static mutable fields, caches you fill during the build |
| write in canonical orientation | read rotation or absolute position (you don't get them, on purpose) |

The same applies to [Features](Features), [processors](Block-Processors) (use `ctx.roll()`), `ROOM_SELECTED`
listeners and conditions. [Testing](Testing) shows a test that catches violations. `.nbt` templates are fixed data and
follow the rule automatically.

## Register during initialization
Blueprints, palettes, injections, structures, themes, attachments, named processors/conditions/features: register them
in `onInitialize`. The registries freeze when the first server starts (and pools load); registering later throws.

## Threads
Placement, layouts, attachments and events run on worldgen threads. Everything StructureKit gives you is safe there; your
code must be too (no shared mutable state). Blueprints and baked results are immutable and cached.

## Dedicated servers
The library has no client code and no client entrypoints or mixins; the build fails if that changes
(`checkServerSafe`). Clients should have the mod as well (see [FAQ](FAQ)).

## Compatibility
- **Several mods injecting into one pool:** ordered by priority, then id; duplicates skipped; destructive operations first.
- **Data packs editing the same pools:** injections are applied when the pools load, after data packs.
- **One mixin**, at the end of `Structure.generate` (for attachments and `STRUCTURE_GENERATED`); everything else uses
  Fabric API events.
- **Adding content to an existing world:** only newly generated chunks and structures get it.
- **Removing a mod that registered blueprints:** its pieces place nothing (one warning each) and keep their saved data,
  so adding the mod back restores them in chunks not generated yet.
- **Changing a blueprint's size:** pieces saved before keep their original box (clipped).
- **Removing StructureKit itself:** vanilla drops pieces of unknown types when it loads structure starts (logged as
  errors) and keeps the vanilla parts. Blocks already placed stay; StructureKit content of chunks not generated yet is lost.
