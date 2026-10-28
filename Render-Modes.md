# Render Modes

Every scene chooses how it is rendered: `hybrid` (default) rasterizes the visible surfaces and path traces the light, `path` path traces everything, and `raster` only rasterizes, without ray tracing.

```java
@Override
protected void build() {
    renderSettings().setRenderMode("hybrid");   // or "path", "raster"
}
```

On GPUs without hardware ray tracing, such as integrated graphics, Lumvex always uses `raster`. To test that on any GPU, or to pick a GPU by name, start the game with:

```
-Dlumvex.noraytracing=true
-Dlumvex.gpu=intel
```

![Hybrid, path tracing and raster compared](images/render_modes.gif)
