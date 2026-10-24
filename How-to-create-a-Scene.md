# Building a Scene

A level in Lumvex is created by subclassing `Scene` and overriding the `build()` method. Inside `build()`, you configure the environment lighting, adjust path tracing parameters, and populate the world with your `GameObject` instances.

Using the `Player`, `Wall`, and `Materials` classes from the previous sections, we can assemble a complete courtyard scene:

```java
package org.example;

import dev.lumvex.game.Color;
import dev.lumvex.game.Scene;
import dev.lumvex.game.Vec3;

public class CourtyardScene extends Scene {

    @Override
    protected void build() {
        // 1. Lighting & Rendering Settings
        lighting().setSun(new dev.lumvex.game.Vec3(0.6f, 0.35f, -0.5f), new Color(1.0f, 0.85f, 0.65f), 3);
        renderSettings().setBounces(4);
        renderSettings().setExposure(1.1f);

        // 2. Ground & Perimeter Walls
        add(new Wall("Ground", new Vec3(0, -0.1f, 0), new Vec3(30, 0.2f, 30), Materials.STONE));
        add(new Wall("Wall north", new Vec3(0, 1.5f, -10), new Vec3(20, 3, 0.4f), Materials.PLASTER));
        add(new Wall("Wall south", new Vec3(0, 1.5f, 10), new Vec3(20, 3, 0.4f), Materials.PLASTER));
        add(new Wall("Wall west", new Vec3(-10, 1.5f, 0), new Vec3(0.4f, 3, 20), Materials.PLASTER));
        add(new Wall("Wall east", new Vec3(10, 1.5f, 0), new Vec3(0.4f, 3, 20), Materials.PLASTER));


        // 4. Spawn Player
        add(new Player(new Vec3(0, 1.65f, 7)));
    }
}
```