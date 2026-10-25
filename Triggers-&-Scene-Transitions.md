To create areas that detect when a player enters them (like a portal or a pressure plate), you set a `Collider` as a trigger. Triggers don't block movement but still fire intersection events.

```java
package org.example;

import dev.lumvex.game.Collider;
import dev.lumvex.game.GameObject;
import dev.lumvex.game.Vec3;

public class Portal extends GameObject {
    public Portal(Vec3 position) {
        super("Portal");
        setPosition(position);
        
        // Add a trigger box collider
        addComponent(new Collider(new Vec3(1.8f, 2.4f, 0.6f))).setTrigger(true);
        addScript(new PortalTravel());
    }
}
```

```java
package org.example;

import dev.lumvex.game.ObjectScript;
import dev.lumvex.game.OnTrigger;

public class PortalTravel extends ObjectScript {
    // Triggers when an object tagged "player" enters the volume
    @OnTrigger("player")
    void travel() {
        System.out.println("Travelling to a new scene!");
        // Switch to a new scene
        loadScene(NextScene.class);
    }
}
```