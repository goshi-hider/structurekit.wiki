# Connectors

A connector marks an opening on a face of a blueprint.

```java
.connector("entrance", ConnectorType.DOOR, 4, 1, 0, Facing.NORTH, 1, 2)   // name, type, x, y, z, facing, width, height
.connector("east", ConnectorType.CORRIDOR, 8, 1, 3, Facing.EAST)          // width and height default to 1
```

- `facing` points **out of** the blueprint and must be horizontal. The given cell is the anchor: the opening is
  `width` cells wide in the positive direction of the axis across the face (x for north/south faces, z for east/west)
  and `height` cells tall upwards. Rotation and mirroring keep this convention.
- Types: `ConnectorType.CORRIDOR`, `DOOR`, `BRIDGE`, `STAIRS`, or your own `ConnectorType.of("mymod:vent")`.
- Two connectors join when the type and size match and they face each other. Rotation and mirroring turn connectors
  with the blueprint (`blueprint.connectors(rot, mirror)`).

| Used by | Meaning |
|---|---|
| [Pool Injection](Pool-Injection) | where the vanilla jigsaw (street, corridor) meets the piece; pick one with `o.attach(name)` |
| [Room Themes](Room-Themes) | how rooms join; every room needs at least one |
| [Attachments](Attachments) | the face that opens into the host structure (the first connector) |

`/structurekit preview <blueprint>` shows connectors; `/structurekit info <blueprint>` lists them.
