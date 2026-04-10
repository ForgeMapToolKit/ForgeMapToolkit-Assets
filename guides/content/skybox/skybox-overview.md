# The Supreme Commander Skybox

Every map exists inside a dome. Most players never consciously register it, but the skybox shapes the mood of everything they see — the color of the light, the sense of scale, the feeling that the world extends beyond the playfield. Get it right and the map feels alive. Neglect it and something is always slightly off, even if nobody can say why.

## What it is

## What it is

Picture your map sitting under a large upside-down bowl. That bowl is the **sky dome** — 
a hemisphere of geometry that wraps around the entire scene. Its size is derived from 
your map automatically: the radius scales with `MapSize`, and the resolution of the mesh 
is controlled by `SubdivisionsAxis` and `SubdivisionsHeight`. You don't place the dome; 
it's always there. What you control is how it looks.

The dome has two key elevation thresholds. `HorizonHeight` marks the base — below it, 
the dome is invisible and nothing is rendered. `ZenithHeight` marks the top of the 
gradient zone. Between those two values, color blends smoothly from `HorizonColor` at 
the bottom to `ZenithColor` at the top. Above `ZenithHeight`, `ZenithColor` is applied 
fully. That gradient is the foundation everything else is built on.

On top of it sit two optional layers. A **cirrus** system adds animated clouds that drift 
across the dome. A **sky objects** layer places flat billboard sprites — suns, moons, 
planets, star fields — at fixed positions in the sky. The three layers together, 
atmosphere, cirrus, and sky objects, are what a skybox is made of.


![Sky dome cross-section](skybox/Overview/overview-dome.svg)

## The three layers

**Atmosphere** is the base. It's the color gradient of the dome itself — no textures, no geometry, just a smooth blend from horizon to zenith. Everything else sits on top of it.

**Cirrus clouds** are an animated layer that floats across the dome. Four independent noise patterns are multiplied together to produce wispy, organic shapes that drift slowly over time. They're only visible in-game, not in the editor.

**Planets and stars** are flat 2D sprites placed at fixed positions on the dome surface — a sun, a moon, a distant gas giant, a star field. Each one samples a region from a shared texture atlas and can be positioned anywhere in the sky.

## How to set one up

Configuring a skybox by hand means editing raw Lua values blind — no preview, no feedback, just restarting the game repeatedly to check each guess. The **Skybox Generator** in the Forge Map Toolkit replaces that process entirely. It shows a live preview of the dome and its gradient, includes a library of 60+ ready-made skyboxes, and writes everything directly into your map file with a single click.

Using the Generator is strongly recommended over manual editing.

## Where to go next

The following guides cover each layer in detail:

- **Atmosphere** — dome shape, color gradient, horizon blending
- **Cirrus** — the animated cloud layer
- **Planets** — suns, moons, stars, and other sky objects