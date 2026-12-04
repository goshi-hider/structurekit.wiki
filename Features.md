# Features

A `Feature` is a reusable build helper, written in the blueprint's coordinates: `(ctx, x, y, z, facing) -> { ... }`.

```java
static final Feature BRAZIER = (c, x, y, z, f) -> c.set(x, y, z, BlockDef.of("minecraft:soul_campfire", "lit", "true"));

Features.register(id("brazier"), BRAZIER);                      // optional: share it by id
Blueprint.builder(id("camp"), 9, 3, 9)
    .feature(BRAZIER, 4, 1, 4, Facing.NORTH)                    // by instance
    .feature(id("brazier"), 2, 1, 2, Facing.NORTH)              // by id (any mod's)
    .build();
```

Unknown ids fail at `build()`. Features follow the same rules as any build code
([Rules](Rules-Threads-and-Compatibility)).
