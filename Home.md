# Welcome to the Lumvex Wiki

Welcome to the official documentation for **Lumvex Core**, a game engine for Java (you already know that). 

Because Lumvex operates as a library without a standalone visual editor, scenes, materials, and gameplay logic are written directly in Java using the `dev.lumvex.game` package.

> **Lumvex 1.2.0** brings hybrid rendering, render modes per scene, a raster fallback for GPUs without ray tracing (integrated graphics included), relief on textures and a lot of speed for large scenes. See [Render Modes](https://github.com/LumvexJava/Lumvex/wiki/Render-Modes) and the [changelog](https://github.com/LumvexJava/Lumvex/blob/main/CHANGELOG.md).

---

## Getting Started: Step-by-Step Guide

Follow these guides in order to build and launch a complete, interactive 3D courtyard scene from scratch:

1. **[Creating a Player](https://github.com/LumvexJava/Lumvex/wiki/Creating-a-Player)**  
   Set up a first-person `Player` entity with a camera, tags, and a collision box.
2. **[Player Controller](https://github.com/LumvexJava/Lumvex/wiki/Player-Controller)**  
   Write an `ObjectScript` to handle mouse look, cursor locking, and 3D movement.
3. **[Defining PBR Materials](https://github.com/LumvexJava/Lumvex/wiki/Defining-PBR-Materials)**  
   Create physically based materials including matte surfaces, metals, refractive glass, and emissive light sources.
4. **[Walls & Blocks](https://github.com/LumvexJava/Lumvex/wiki/Walls-&-Blocks)**  
   Build reusable static level geometry with procedural box meshes and automatic colliders.
5. **[How to Create a Scene](https://github.com/LumvexJava/Lumvex/wiki/How-to-create-a-Scene)**  
   Assemble your materials, walls, and player into a level and configure path tracing settings (sunlight, bounces, exposure).
6. **[Running the Game](https://github.com/LumvexJava/Lumvex/wiki/Running-the-Game)**  
   Initialize the `Game` window, register your scene, and start the engine loop.

---

## Rendering

* **[Render Modes](https://github.com/LumvexJava/Lumvex/wiki/Render-Modes)**  
  Hybrid, path tracing or raster per scene, GPUs without ray tracing, choosing the GPU, and a side-by-side comparison.
* **[Lighting](https://github.com/LumvexJava/Lumvex/wiki/Lighting)**  
  Sun, procedural and night sky, HDR panoramas, point lights, glowing surfaces and the aerial perspective.
* **[Textures & 3D Models](https://github.com/LumvexJava/Lumvex/wiki/Textures-&-3D-Models)**  
  Texture sets, relief mapping, glTF models and Poly Haven assets.
* **[Render Settings & Debugging](https://github.com/LumvexJava/Lumvex/wiki/Render-Settings-&-Debugging)**  
  Bounces, sample limit, exposure, render scale, debug views and testing options.

## Gameplay

* **[Event Handling](https://github.com/LumvexJava/Lumvex/wiki/Event-Handling)**: keys and mouse buttons as annotated methods.
* **[Interactivity & Events](https://github.com/LumvexJava/Lumvex/wiki/Interactivity-&-Events)**: scripts that call each other, switches and doors.
* **[Physics & Collisions](https://github.com/LumvexJava/Lumvex/wiki/Physics-&-Collisions)**: reacting to collisions and trigger volumes.
* **[Physics & Rigidbodies](https://github.com/LumvexJava/Lumvex/wiki/Physics-&-Rigidbodies)**: falling crates and moving platforms.
* **[Triggers & Scene Transitions](https://github.com/LumvexJava/Lumvex/wiki/Triggers-&-Scene-Transitions)**: portals and switching scenes.
* **[Adding User Interfaces](https://github.com/LumvexJava/Lumvex/wiki/Adding-User-Interfaces)**: HUDs and menus with `Canvas`.

---

## Quick Links

* **[Main Repository & Installation Guide](https://github.com/LumvexJava/Lumvex)** — Maven/Gradle setup, system requirements, and architecture overview.
