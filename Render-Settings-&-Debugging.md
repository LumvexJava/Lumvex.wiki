# Render Settings & Debugging

The render settings of a scene control the quality of the path tracer. More bounces give more indirect light but cost frame rate; the sample limit decides when a still image is finished.

```java
renderSettings().setBounces(4);
renderSettings().setSampleLimit(100);
renderSettings().setExposure(1.2f);
```

![1, 2, 3 and 8 bounces compared](images/light_bounces.gif)

The render scale traces fewer pixels and scales the image up, which trades sharpness for frame rate.

```java
game.setRenderScale(0.6f);
```

Debug views show what the renderer sees, e.g. normals (1), albedo (2) or the history length (4); 0 is the normal image.

```java
@OnKey("F3")
void nextDebugView() {
    render().debugView((render().debugView() + 1) % 9);
}
```
