# Running the Game (Entry Point)

To launch your scene, create a standard Java `main` method, instantiate `Game`, register your `CourtyardScene`, and call `start()`.

```java
package org.example;

import dev.lumvex.game.Game;

import java.io.IOException;

public class Main {
    public static void main(String[] args) throws IOException {
        Game game = new Game("Rooms");
        game.setFullscreen(true);
        game.addScene(new CourtyardScene());
        game.start();
    }
}
```