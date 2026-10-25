For objects that fall, bounce, or carry the player, you use a `RigidBody` component. A rigidbody can be `DYNAMIC` (fully simulated physics), `KINEMATIC` (moved by a script, pushes dynamic objects), or `STATIC` (immovable architecture).

```java
package org.example;

import dev.lumvex.game.BodyType;
import dev.lumvex.game.GameObject;
import dev.lumvex.game.Mesh;
import dev.lumvex.game.MeshRenderer;
import dev.lumvex.game.RigidBody;
import dev.lumvex.game.Vec3;

public class Crate extends GameObject {
    public Crate(Vec3 position) {
        super("Crate");
        setPosition(position);
        addComponent(new MeshRenderer(Mesh.box(1f), Materials.WOOD));
        
        // A dynamic physics body that responds to gravity and collisions
        addComponent(new RigidBody(BodyType.DYNAMIC, new Vec3(1f, 1f, 1f)));
    }
}
```

To create a moving platform that carries the player and pushes crates, use `KINEMATIC`:

```java
public class Lift extends GameObject {
    public Lift(Vec3 position) {
        super("Lift");
        setPosition(position);
        addComponent(new MeshRenderer(Mesh.box(2.2f, 0.2f, 2.2f), Materials.IRON));
        
        // A kinematic body that can carry the player and push crates
        addComponent(new RigidBody(BodyType.KINEMATIC, new Vec3(2.2f, 0.2f, 2.2f)));
        addScript(new LiftMotion());
    }
}
```

To move a kinematic body from a script, you should use `object().teleport(newPosition)`.