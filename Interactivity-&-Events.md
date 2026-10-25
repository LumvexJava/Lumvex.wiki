Scripts can expose methods that other scripts can call by name. This is helpful for wiring up switches, levers, and doors without tight coupling.

```java
package org.example;

import dev.lumvex.game.Event;
import dev.lumvex.game.ObjectScript;

public class DoorMotion extends ObjectScript {
    private boolean open = false;

    // The @Event annotation exposes this method to the call() API
    @Event("toggleDoor")
    void toggle() {
        open = !open;
        System.out.println("Door is now " + (open ? "open" : "closed"));
    }
}
```

You can trigger this event from a button using `@OnClick`:

```java
package org.example;

import dev.lumvex.game.GameObject;
import dev.lumvex.game.ObjectScript;
import dev.lumvex.game.OnClick;

public class Switch extends ObjectScript {
    private final GameObject targetDoor;

    public Switch(GameObject targetDoor) {
        this.targetDoor = targetDoor;
    }

    @OnClick
    void pushButton() {
        // Triggers the @Event("toggleDoor") method on the door
        targetDoor.call("toggleDoor");
    }
}
```
