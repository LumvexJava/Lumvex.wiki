# Textures & 3D Models

A textured material uses a folder of maps below `assets/`, for example a texture set from [Poly Haven](https://polyhaven.com). The number repeats the texture: 0.5 covers two meters. Sets with a height map also get relief.

```java
Material brick = Material.textured("textures/brick_dark_weathered", 0.5f);
Material orangePlaster = Material.textured("textures/white_plaster_02", 0.5f).withAlbedo(Color.hex("#FF7418"));
```

A `ModelRenderer` draws a `.glb` model with its own materials.

```java
GameObject chair = new GameObject("Chair");
chair.setPosition(new Vec3(1, 0, -2));
chair.addComponent(new ModelRenderer("models/WoodenChair_01.glb"));
add(chair);
```

`setRecentered(true)` puts the model's center on its object and its lowest point on the ground; `setNode` shows only the parts whose name starts with the given text.

```java
ModelRenderer tree = new ModelRenderer("models/island_tree_02.glb");
tree.setRecentered(true);
tree.setNode("island_tree_02_geometry_nodes");
```
