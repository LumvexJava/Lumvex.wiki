# Player Controller (Free-Fly Movement & Mouse Look)

To handle input and move the `Player` object, we create a script by subclassing `ObjectScript`. 

The following `PlayerController` implements a free-flying camera with mouse look, 3D directional movement, and a sprint modifier:

```java
package org.example;

import dev.lumvex.game.Input;
import dev.lumvex.game.ObjectScript;
import dev.lumvex.game.OnMouse;
import dev.lumvex.game.Vec3;

public class PlayerController extends ObjectScript {
    private static final float SPEED = 4;
    private static final float EYE_HEIGHT = 1.65f;
    private static final float MOUSE_SENSITIVITY = 0.36f;

    @Override
    public void onUpdate(float dt){
        look();
        fly(dt);
    }

    @OnMouse("LEFT")
    void captureMouse() {
        if (!input().mouseLocked()) input().lockMouse(true);
    }

    private void look() {
        Input in = input();
        if (!in.mouseLocked() || (in.mouseDX() == 0 && in.mouseDY() == 0)) return;
        Vec3 r = object().rotation();
        float pitch = Math.max(-85, Math.min(85, r.x + in.mouseDY() * MOUSE_SENSITIVITY));
        object().setRotation(pitch, r.y + in.mouseDX() * MOUSE_SENSITIVITY, 0);
    }

    private void fly(float dt) {
        Input in = input();
        Vec3 forward = flat(object().forward());
        Vec3 right = flat(object().right());
        Vec3 up = flat(object().up());
        Vec3 direction = forward.mul(in.axis("S", "W")).add(right.mul(in.axis("A", "D"))).add(up.mul(in.axis("Z", "U")));
        if (direction.length() == 0) return;
        float speed = SPEED * (in.isDown("SHIFT") ? 2 : 1);
        object().move(direction.normalized().mul(speed * dt));
    }

    private static Vec3 flat(Vec3 v) { return new Vec3(v.x, v.y, v.z).normalized(); }
}
```