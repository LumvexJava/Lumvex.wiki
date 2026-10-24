# Creating a Player

In Lumvex, a player is built by subclassing `GameObject` and assembling the required components and scripts in its constructor. 

The following example sets up a first-person player entity with a camera, a bounding-box collider, and a movement script:

```java
package org.example;

import dev.lumvex.game.Camera;
import dev.lumvex.game.Collider;
import dev.lumvex.game.GameObject;
import dev.lumvex.game.Vec3;

public class Player extends GameObject {
    public static final String TAG = "player";

    public Player(Vec3 eyePosition) {
        super("Player");
        setPosition(eyePosition);
        addTag(TAG);
        addComponent(new Camera());
        addComponent(new Collider(new Vec3(0.45f, 1.35f, 0.45f), new Vec3(0, -0.6f, 0)));
        addScript(new PlayerController());
    }
}
```