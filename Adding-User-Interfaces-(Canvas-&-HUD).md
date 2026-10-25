Lumvex allows you to overlay 2D user interfaces onto your 3D view using the `Canvas` class. A canvas can contain multiple `UiElement`s like `Label`s, `Button`s, or `Image`s. 

To create a HUD, subclass `Canvas` and define your elements in the constructor. Then attach it to your scene.

```java
package org.example;

import dev.lumvex.game.Canvas;
import dev.lumvex.game.Label;
import dev.lumvex.game.Anchor;

public class Hud extends Canvas {
    public final Label score = add(new Label("Score", "Coins: 0"));

    public Hud() {
        super("HUD");
        // Anchor the label to the top-left of the screen
        score.setPosition(Anchor.TOP_LEFT, 40, 30);
    }
}
```

To update the HUD from a script (e.g., inside your `PlayerController` or a game manager script):
```java
// inside a script's onUpdate() or event method:
ui(Hud.class).score.setText("Coins: " + coins);
```