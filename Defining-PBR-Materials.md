Since Lumvex is a path tracing engine, materials are physically based (PBR) and react naturally to light, reflections, and refraction. Because `Material` instances are immutable value types, it is good practice to define reusable materials as `static final` constants in a shared utility class.

```java
package org.example;

import dev.lumvex.game.Color;
import dev.lumvex.game.Material;

public class Materials {
    public static final Material STONE = Material.color(new Color(0.55f, 0.52f, 0.48f)).withRoughness(0.8f);
    public static final Material PLASTER = Material.color(new Color(0.85f, 0.8f, 0.72f)).withRoughness(0.9f);
    public static final Material WOOD = Material.color(new Color(0.45f, 0.28f, 0.15f));
    public static final Material IRON = Material.metal(new Color(0.1f, 0.1f, 0.1f)).withRoughness(0.4f);
    public static final Material GOLD = Material.metal(new Color(1.0f, 0.78f, 0.34f)).withRoughness(0.2f);
    public static final Material GLASS = Material.glass(new Color(0.9f, 0.97f, 1f), 1.5f);
    public static final Material LAMP_GLOW = Material.color(Color.WHITE).withEmission(new Color(1f, 0.7f, 0.35f), 40);
    public static final Material RED = Material.color(new Color(0.9f, 0.0f, 0.0f));
    public static final Material GREEN = Material.color(new Color(0.0f, 0.8f, 0.0f));
    public static final Material BLUE = Material.color(new Color(0.0f, 0.1f, 0.7f));
}
```