# Registry and Saved Worlds

## Registry

```java
StructureKit.registerBlueprint(HOUSE);          // during mod init; returns the blueprint
StructureKit.blueprint(id("house"));            // Optional<Blueprint>
StructureKit.blueprintsWithTag("houses");       // tags from .tags(...)
StructureKit.blueprintIds();
```

Blueprints placed by structures, injections, themes, attachments and events must be registered, because saved pieces
find their blueprint by id. Tags use lower case letters, digits and `_ . : / -`. Debug: `/structurekit list blueprints
[tag]`, `/structurekit list tags`.

The registry freezes when the first server starts; registering after that throws.

## What a saved piece contains
Only: **blueprint id, position, rotation, mirror, seed, palette id** (if not the default) **and bounds**. Never blocks,
never code. When a chunk is generated later, the piece rebuilds its blocks from the blueprint.

| Situation | What happens |
|---|---|
| blueprint missing (mod removed) or its build throws | the piece places nothing, logs one warning and keeps its data unchanged |
| the mod comes back | the piece places normally in chunks not generated yet |
| blueprint size changed | the piece stays clipped to its saved bounds |
| palette id not registered any more | the blueprint's default palette is used, with a warning |

Pool elements (`structurekit:blueprint`) never fail to load, even for unknown blueprints, because vanilla throws when a
pool element cannot be decoded.

`/structurekit piecetest <blueprint>` checks the round trip in game.
