# Water Reflections

Water that looks good reflects. Water that looks bad doesn't — or at least not the right thing. This guide explains what the water actually reflects, why the default setting rarely fits your map's atmosphere, and how to take full control of it with your own texture.

## What gets reflected?

The engine uses two reflection sources at the same time:

**Sky reflection (`SkyReflection`)** — A cubemap texture is projected onto the water surface to simulate the sky above. This is the dominant reflection on open water far from units. It gives water that mirror-like quality where you can make out horizon/zenith colors and add realism.

**Unit reflection (`UnitReflection`)** — Units, buildings, and other objects are reflected in the water near them. This is an approximation, not a perfect mirror, but it adds a lot of life to scenes with armies moving through water.

Both are blended together dynamically — where units exist, their reflection takes over. Where there are none, the sky dominates.

![Reflection blend diagram](water/reflections-blend.svg)

This means: **the sky texture is by far the biggest visual lever you have when it comes to water reflections.**

---

## From generic to atmospheric

The map below (Helheim) shows the same location with three different cubemap textures. Everything else — lighting, water parameters, camera position — is identical.

### Step 1 — The engine default

:::comparison
water/default_envcube.png | Helheim with the default EnvCube texture
:::

This is `DefaultEnvCube.dds`, the texture the engine falls back to when none is specified. It shows a generic overcast daytime sky with cold, neutral light. The water looks technically fine, but it doesn't fit any map in particular — it has no atmosphere. On a dark/apocalyptic map like Helheim, a bright daytime sky showing up in the reflections is an obvious mismatch. So how do we fix this issue?

### Step 2 — A fitting vanilla texture

:::comparison
water/fitting_envcube.png | Helheim with a matching vanilla EnvCube texture
:::

We're browsing through the vanilla-library in the Map Editor and search for Textures which roughly fit in our color scheme. 
Now that we've got a nice overlook over all textures and have some of them under consideration we can now select our textures which we like best.
Here, an existing cubemap from the game was chosen that fits the night atmosphere in terms of color — darker, more blue. This is already a clear improvement and will be good enough for a lot of maps. The trade-off: a vanilla texture was made for multiple different scenes and will never fit exactly your map - you can just get close.

### Step 3 — A custom asset

:::comparison
water/custom_envcube.png | Helheim with a custom-made EnvCube texture
:::

If you're not satisfied with the vanilla textures and want to have a customized Reflection perfectly fitting your skybo, you should try to create a custom Reflection Texture.
This cubemap was built specifically for Helheim. The crescent moon and clouds the player sees in the sky above the map now reflect in the water as well — the reflection and the actual sky tell the same story. This is the difference between water that looks good and water that feels *right*.

---

## The cubemap: what is it exactly?

A cubemap is a special texture that stores a complete 360° sky — split across six faces of a virtual cube: top, bottom, left, right, front, back. When the shader calculates where a reflection ray on the water would land, it looks up the answer in this texture.

Unfolded, a cubemap looks like this — six faces arranged in a cross layout:

![DefaultEnvCube unfolded](water/DefaultEnvCube-combined.png)

:::comparison
water/DefaultEnvCube.png | DefaultEnvCube.dds — the engine default
water/SkyCube_blue.png | SkyCube_blue.dds — a vanilla alternative
water/SkyCube_custom.png | SkyBox_Reflect.dds — custom asset for Helheim
:::

The texture is set via `EnvCube Texture Path` in the WaterTab under Light Settings. Change that path and you change what the water reflects.

> **Note:** The cubemap only affects the reflection in the water. The actual sky the player sees above the map is not affected.

---

## Why water reflects more strongly toward the horizon

If you've noticed that water looks far more mirror-like when viewed at a shallow angle compared to straight down — that's physics, not a bug. This is called the **Fresnel effect**: the shallower the viewing angle on a water surface, the more reflective it appears. Looking straight down, you see through the water; toward the horizon, it becomes a mirror.

The engine calculates this automatically. You don't set it and you can't override it — it just happens. What you do control is the overall **strength** of the sky reflection:

**`SkyReflection`** is a multiplier:
- `1.0` — natural strength
- Higher — more mirror-like, even at steep viewing angles
- Lower — more subdued reflections overall

> The value `1.5` found in older maps is treated by the shader as `1.0` — this is a built-in backwards-compatibility fix.

---

## Summary: where to start

If your water - when looking at it from a shallow angle - doesn't fit your map, the cubemap texture is almost always the first thing to look at:

1. It points to `DefaultEnvCube.dds` → you get a generic daytime sky that rarely fits any specific map.
2. A vanilla cubemap with a similar color mood → clear improvement, a good compromise for quick results.
3. A custom cubemap tailored to the map → maximum atmosphere, sky and water tell the same story.

If reflections are too strong or too weak overall, adjust `SkyReflection`. Units not reflecting clearly? That's `UnitReflection` — though on High fidelity settings, part of that runs automatically.