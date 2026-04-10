# Planets & Stars

Planets and stars are the 2D objects you place directly inside the sky dome. A sun, a distant moon, a gas giant on the horizon, a scattered field of stars — all of these are the same type of object: a flat rectangular sprite, positioned somewhere on the inside surface of the dome, showing a portion of a texture.

## What a planet actually is

Every planet or star is a **billboard** — a flat rectangle that always faces the camera. No matter where the player looks or moves, the planet always presents its flat face toward the viewer. Because it lives on the dome which moves with the camera, it appears fixed in the sky at all times.

The rectangle has:
- A **position** in 3D space (where on the dome it sits)
- A **size** (how large it appears)
- A **rotation** (tilted in-plane — for adding axial tilt or varied star orientations)
- A **UV region** (which part of the texture sheet to show)

![Planet billboard on dome diagram](skybox/planets-billboard.svg)

## Position: placing objects in the sky

A planet's position is a 3D coordinate — X, Y, Z. The numbers look large (thousands of units) because they refer to world-space positions on the dome's surface, which has a radius of over a thousand units.

The three axes determine where in the sky the object appears:

- **Y** controls elevation — how high in the sky. Positive Y moves it upward (toward zenith), negative Y pushes it toward or below the horizon. A Y value of `1800` is near the top of the dome; `-100` is near or below the horizon.
- **X and Z** together control the horizontal position — compass direction. Think of them as how far east/west (X) and north/south (Z) the object is placed.

The magnitude of X and Z relative to each other determines the azimuth angle. To place a planet exactly east, use a large positive X and Z near zero.

> **Tip:** You don't need to calculate exact positions by hand. In the Skybox Generator, click anywhere on the dome preview to place a planet at that location. The coordinates are computed automatically.

![Position coordinate system on dome](skybox/planets-position.svg)

## Scale: how large the object is

`Scale` is a 2D value (x, y) that sets the width and height of the sprite in world units. Equal x and y = square object (for planets, moons, round stars). Unequal x and y = stretched, for elongated objects.

For the Fungal Spore World:
- The large central planet: `Scale = (580, 580)` — enormous, dominates the sky
- Small stars: `Scale = (22–55, 22–55)` — varied sizes for depth

Large planets placed high in Y will appear dramatic. Small objects near Y = 0 read as background stars.

## Rotation: tilting the sprite

`Rotation` is an angle in radians (0 to 2π, approximately 0 to 6.28) that spins the sprite around the axis pointing toward the camera. For planets this is rarely needed. For stars it's useful to break up the repetition when many sprites use the same texture — different rotation angles make identical star sprites look distinct.

## UV: which part of the texture to show

This is the key to using one texture for many different objects. The `Uv` field defines a **rectangular window** into the albedo/glow textures:

```
Uv = { x, y, z, w }
```

Where x, y is the top-left corner of the window and z, w is the size of the window — all in 0–1 texture coordinates.

Think of the texture as a grid of sprites:

![UV grid showing 4 quadrants with example sprites](skybox/planets-uv-grid.svg)

The default texture has four quadrants (2×2 grid). Each quadrant is 0.5 × 0.5 in UV space:
- Top-left: `(0.0, 0.0, 0.5, 0.5)` — typically a large planet
- Top-right: `(0.5, 0.0, 0.5, 0.5)` — another planet variant
- Bottom-left: `(0.0, 0.5, 0.5, 0.5)` — star cluster or nebula
- Bottom-right: `(0.5, 0.5, 0.5, 0.5)` — small stars or moon

In the Fungal Spore World, the large planet uses `Uv = (0.0, 0.0, 0.5, 0.5)` — the top-left quadrant. The many small stars mostly use `(0.5, 0.0, 0.5, 0.5)` — the top-right quadrant, which contains a simple star sprite.

## Two texture slots: Albedo and Glow

Planets draw from two separate textures:

**Albedo** (`Albedo`) — the visible color of the planet. This is what you see as the planet's surface color, ring, or glow shape.

**Glow** (`Glow`) — a glow mask. The alpha channel of this texture controls how much each pixel "blooms" outward. `DecalGlowMultiplier` (set in atmosphere settings) controls the overall glow intensity.

Both textures are map-wide — all planets on your map share the same albedo and glow texture. The UV region selects which part of the sheet each planet shows.

## Stars: many planets at once

Stars are just many small planet objects with tiny scales, spread across the dome. The Skybox Generator can place dozens or hundreds of stars automatically using a cluster distribution — this is what all those entries with Y values near -100 to 3000 are in the Fungal Spore World example.

Each star gets a random position, a random rotation, and a random scale within a defined range, all sampling the same star UV region from the texture.

## Practical tips

- Place your dominant object (sun, primary planet) first and build the rest around it.
- Vary star scales even slightly — identical sizes look artificial.
- A very large planet (scale 400–800) placed with a high Y value (near zenith) creates dramatic sci-fi skies.
- Objects with Y below approximately `-200` will clip below the horizon and become invisible.
- The albedo texture's alpha channel determines transparency — fully opaque sprites look painted-on; partially transparent ones blend more naturally with the sky gradient.



## The albedo and glow textures

**Albedo** refers to a 2D Texture which contains sky-objects like stars or planets. The engine decides which part of the 2D Texture gets put into the sky via UV-Mapping. Those sprites can be everyhwere in the space. You can either choose a vanilla Textures or you can make a custom Texture. with that you can create astounishing results.
(add more infos once ive figured the issues with the custom skybox rendering) (it needs like specifi alpha channel stuff so the border of the texture doesnt appear behind the atmosphere)

> Dont use X/Y Values which are bigger than 14000. The view distance is limited to 15000 which means that you'll lose some stars when youre further away. the biggest map commonly played are 20x20 (1024) so if the player is at the very end of the map he can just see every star still rendered.

**Glow** refers to a 2D black and white image. The dark areas tell "at this spot should be light emitted" (glwoing effect). white areas dont emit light. This gets multiplied by the DecalGlowMultiplier.

### DecalGlowMultiplier

This controls how brightly planet and star objects glow. It's a map-wide multiplier that affects all planets/decals in the sky. Keep the values moderate. High values ( usually > 1.2) create ugly artefacts and show the borders of "where it was cut-out".Id recommend keeping it between 0 and 1.1.



