# Attachments

For structures that are **not** jigsaw (strongholds, mineshafts, fortresses, pyramids, igloos, ...), which have no
template pools. An attachment adds blueprints to a structure when its start is generated; they are saved with it.
Which anchor suits which structure: [Vanilla Structures](Vanilla-Structures).

```java
StructureKit.attach(id("stronghold_study"))
    .to(VanillaStructures.STRONGHOLD)                       // or toTag(...), or several ids
    .add(STUDY, 1)                                          // weighted blueprint options
    .anchor(Anchor.piece(VanillaPieces.STRONGHOLD_STRAIGHT))
    .chance(0.8).count(1, 3).attempts(16).priority(0)
    .when(Conditions.difficultyAtLeast(Difficulty.EASY))
    .processors(Processors.mossify(0.3))
    .register();
```

## Anchors
| Anchor | Places the blueprint |
|---|---|
| `piece(types...)` | against a piece of one of these types, turning its **first connector** towards it and opening through the piece's wall (put the connector at y = 1) |
| `pieceAt(yOffset, types...)` | the same with a vertical offset |
| `openPiece(yOffset, types...)` | against pieces without a wall at their box edge (mineshaft tunnels: `-1`) |
| `besideOnSurface(gap)` | next to the structure's box, on the terrain surface |
| `besideAtBase(gap)` | next to the box, at its bottom |
| `onTop()` | on top of the box |

## Rules
- `chance` per structure, `count(min, max)` copies (at most 16), `attempts` per copy.
- No overlap with any piece of the structure or another attachment; everything within 8 chunks of the start.
- The condition is checked at each copy's centre. `palette(p)` and `processors(...)` apply to the attached pieces.
- Deterministic from world seed, start chunk, structure id and attachment id.

## Limits
Not part of vanilla's layout, only new structure starts get them, `/locate` is unchanged, boxes not shapes. Details:
[Vanilla Structures](Vanilla-Structures#attachment-limits). Debug: `/structurekit list attachments`,
`/structurekit dump pieces` (piece types and boxes where you stand).
