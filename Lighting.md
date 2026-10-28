# Lighting

A scene is lit by a sun and a sky. The direction points from the scene towards the sun; an intensity of about 3 is a clear day.

```java
lighting().setSun(new Vec3(0.6f, 0.35f, -0.5f), new Color(1.0f, 0.85f, 0.65f), 3);
lighting().setSkyIntensity(1f);
```

For a night scene, the sky turns dark with stars and the sun acts as the moon.

```java
lighting().setNight(true);
```

An HDR panorama from `assets/hdri/` replaces the sky and lights the scene like a real place.

```java
lighting().setEnvironment("hdri/belfast_sunset_puresky_4k.hdr", 1f);
```

A `PointLight` is a small glowing sphere at its object's position, such as a bulb.

```java
PointLight light = new PointLight(new Color(1f, 0.75f, 0.5f), 3000);
light.setRadius(0.06f);
addComponent(light);
```

Emissive materials light their surroundings on their own, without an extra light.

```java
Material neon = Material.color(Color.WHITE).withEmission(new Color(1f, 0.4f, 0.1f), 40);
```
