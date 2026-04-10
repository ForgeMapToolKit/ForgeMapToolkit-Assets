# Cirrus Clouds

Cirrus clouds are the thin, wispy layer of cloud that drifts slowly across the sky. They're what makes a static sky feel like a living atmosphere — a subtle constant motion that you notice without realizing you're noticing it.

In Supreme Commander, cirrus clouds are not individual objects. They're a single animated texture pattern projected across the entire dome, created by combining four separate noise layers.

## How the cloud pattern forms

The engine takes one cloud texture and samples it **four separate times**, each time at a different scale, speed, and direction. It then multiplies all four samples together to produce the final cloud opacity at each point on the dome.

Because the layers move independently in different directions, their combined pattern is constantly shifting — streaks appear, thicken, and dissolve without ever repeating exactly.

> **The key insight:** Multiplying means that a point is only bright (cloudy) when *all four layers* are bright at that location simultaneously. One dark layer cancels everything. This creates sparse, high-contrast wisps rather than uniform cloud cover.

The interactive diagram below shows exactly this — four independent noise layers and their multiplied result:

:::html skybox/Cirrus_Clouds/cirrus_layer_multiplication.html :::

## How the shader actually works

From `sky.fx`, the `CirrusPS` pixel shader reads this directly:

```hlsl
float c0 = tex2D(cirrusSampler, pixel.texcoord0.xy).r;
float c1 = tex2D(cirrusSampler, pixel.texcoord0.zw).g;
float c2 = tex2D(cirrusSampler, pixel.texcoord1.xy).b;
float c3 = tex2D(cirrusSampler, pixel.texcoord1.zw).a;
float alpha = cirrusMultiplier * c0 * c1 * c2 * c3;
return float4(cirrusColor, alpha);
```

All four layers sample the **same texture** (`CirrusTexture`) but each reads a different channel — `.r`, `.g`, `.b`, `.a`. So one DDS file provides four completely independent noise patterns at no extra cost. The tex coordinates are computed per-vertex in `DomeVS` using each layer's `frequency`, `speed`, and `direction`.

## CirrusMultiplier

Before the four-layer product is applied to the dome, it gets multiplied by a global scale value: `CirrusMultiplier`.

- `0.0` = no clouds visible at all
- `1.0` = moderate cloud density
- `3.8` (Fungal Spore World) = heavy, dramatic cloud coverage
- Values above `~5.0` typically produce a fully overcast sky

This is the main dial for overall cloud density. Start here before touching individual layer settings.

## CirrusColor

All cirrus clouds share a single color. `CirrusColor` is a RGB value that tints the entire cloud layer.

- Bright white `(1, 1, 1)` = Earth-like clouds
- Warm orange `(0.65, 0.28, 0.12)` = volcanic / alien sky (Fungal Spore World)
- Cool blue-grey `(0.5, 0.55, 0.65)` = overcast / icy
- Pure dark `(0, 0, 0)` = invisible clouds (effectively disables them)

The cloud color should complement your HorizonColor and ZenithColor. Cirrus clouds are **additive** — the shader outputs `float4(cirrusColor, alpha)` blended with `SrcAlpha / InvSrcAlpha`, so they add this color on top of the sky gradient wherever they appear.

## The four layers: Frequency, Speed, Direction

Each of the four cirrus layers has three properties:

**Frequency** (`frequency.x`, `frequency.y`) — How many times the cloud texture repeats across the dome. Higher values = smaller, finer cloud details. Lower values = large, sweeping patterns. The x and y axes can differ, which stretches the pattern horizontally or vertically into streaks.

**Speed** — How fast this layer scrolls across the dome. Very small values (0.05–0.2) look natural. Larger values look like a timelapse. Each layer should have a slightly different speed to break up repetition.

**Direction** — A 2D vector (`direction.x`, `direction.y`) pointing which way this layer drifts. The shader normalizes it internally (`normalize(cirrus.direction)`), so the magnitude doesn't matter — only the angle does. The four layers should point in clearly different directions. If they all drift the same way, the pattern slides as a block rather than generating the churning interference of real high-altitude wind.

![Frequency, speed and direction parameters for all four layers — Permafrost Dawn example](skybox/Cirrus_Clouds/cirrus_layer_params.svg)

## Example: Fungal Spore World cirrus

From the example file — four layers combining to create a heavy reddish-orange cloud cover:

| Layer | Frequency X | Frequency Y | Speed | Direction |
|---|---|---|---|---|
| 0 | 0.00025 | 0.00025 | 0.15 | (0.5, 0.866) — NE |
| 1 | 0.00078 | 0.00195 | 0.10 | (0.707, 0.707) — E |
| 2 | 0.00132 | 0.00066 | 0.12 | (−0.5, 0.866) — NW |
| 3 | 0.00048 | 0.00120 | 0.08 | (0.866, −0.5) — SE |

Notice: all four directions are spread across different quadrants, and no two speeds are the same. The frequencies are all quite low (large-scale patterns) which suits the heavy, dramatic look of this map.

## Practical starting points

**Thin high-altitude cirrus (Earth-like):**
- CirrusMultiplier: 1.5–2.5
- CirrusColor: (0.85, 0.88, 0.92)
- Frequencies around 0.0003–0.001, speeds 0.05–0.15, varied directions

**Heavy storm clouds:**
- CirrusMultiplier: 4.0–6.0
- CirrusColor: (0.3, 0.3, 0.35)
- Lower frequencies for larger patches, faster speeds

**No clouds / deep space:**
- CirrusMultiplier: 0.0

## The cloud texture

All four layers sample the same texture: `CirrusTexture` (typically `/textures/environment/cirrus000.dds`). Each layer reads a different color channel of this texture (`.r`, `.g`, `.b`, `.a`), so the single texture provides four independent noise patterns for free.

You can replace this texture with a custom one, but the four channels must each contain a valid grayscale noise pattern for the multiplication to work correctly. An all-white channel in any position will effectively reduce the system to a three-layer multiply. An all-black channel zeroes everything.