To react to physics, ensure both objects have a `Collider` or `RigidBody` component. You can filter collisions using the `TAG` system:

```java
import dev.lumvex.game.OnCollision;
import dev.lumvex.game.GameObject;
import dev.lumvex.game.OnTrigger;

public class TrapScript extends ObjectScript {
    // Triggers when an object tagged "player" enters the collider
    @OnCollision("player")
    void hitPlayer(GameObject player) {
        System.out.println("The trap hit the player!");
    }
    
    // Triggers when any object leaves this trigger volume
    @OnTrigger(exit = true)
    void onLeaveTrigger(GameObject other) {
        System.out.println(other.name() + " left the area.");
    }
}
```