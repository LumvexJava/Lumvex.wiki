Lumvex uses a annotation-based event system to respond to inputs and physics collisions, without clogging your `onUpdate` loop.

### Inputs

You can listen for precise keyboard and mouse clicks directly on any `Script` class:

```java
import dev.lumvex.game.OnKey;
import dev.lumvex.game.OnMouse;

public class InteractionScript extends ObjectScript {
    @OnKey("E")
    void interact() {
        System.out.println("Interacted with " + object().name());
    }
    
    // Fires on the right mouse button release
    @OnMouse(value = "RIGHT", released = true)
    void dropItem() {
        // Drop logic
    }
}
```