# Creating Static Level Geometry (Walls & Blocks)

To build level architecture such as walls, floors, or pillars, you can create reusable `GameObject` subclasses that combine procedural meshes with collision components.

```java
package org.example;

import dev.lumvex.game.*;

public class Wall extends GameObject {
    public Wall(String name, Vec3 center, Vec3 size, Material material) {
        super(name);
        setPosition(center);
        addComponent(new MeshRenderer(Mesh.box(size), material));
        addComponent(new Collider());
    }
}
```