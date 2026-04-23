# Water Waves

Waves give water its sense of movement and life. In the engine, waves are not simulated physically — instead, four scrolling normal map textures are layered on top of each other to create the *appearance* of complex wave motion. This guide explains how to control them.

## What is a normal map (for waves)?

A normal map is a texture that encodes surface angles rather than colors. For water, each pixel in the normal map represents "this part of the surface is tilted in this direction" — which tells the lighting and reflection system how to render that spot. As this texture scrolls across the water, it looks like waves are moving.

Four of these textures are combined simultaneously, each at a different scale and speed, which creates the layered complexity of real water.

## The four wave layers

The engine always uses exactly **4 wave texture layers**. Each layer has:

- **Texture** (`TexPath`) — Which normal map to use
- **Repeat rate** (`NormalRepeat`) — How zoomed-in or zoomed-out the texture appears
- **Movement** (`NormalMovement`) — Direction and speed the texture scrolls, as X and Z values

![Four wave layers diagram](water/waves-layers.svg)

### Repeat rate

A low repeat rate (e.g. `0.05`) means the texture is stretched very large — you see big, slow wave features. A high rate (e.g. `0.8`) tiles the texture many times — you see fine, small ripples.

The default setup uses one very large layer for broad ocean swells and three smaller layers for mid-scale and fine detail — this is why the ocean looks like it has multiple "frequencies" of waves.

### Movement direction and speed

`NormalMovement` is a 2D vector where X moves the texture left/right and the second value moves it forward/backward. Negative values reverse the direction.

Mixing different directions across the four layers (so they don't all scroll the same way) creates the chaotic, natural-looking interference pattern of real water.

> **Tip:** If all four layers move in the same direction at the same speed, the waves will look obviously artificial — like a conveyor belt. Use varied angles and speeds.

## Available wave textures

The engine ships with these pre-made wave normal maps:

- `waves1_400m.dds` — Very large scale, broad ocean swells
- `waves1_120m.dds` — Medium scale, standard ocean chop
- `waves1_40m.dds` — Fine scale, surface ripples

You can use the same texture on multiple layers at different repeat rates and movement directions — this is actually what the defaults do.

### Higher quality wave textures (FAF)

FAF provides higher quality versions of these wave textures in the `textures/engine` directory. You can access them by unpacking the `textures.nx2` archive. Using these gives noticeably better results at High fidelity compared to the original engine textures.

## What makes waves look good?

**For calm water** (lakes, still ponds):
- Low movement speeds
- High repeat rates on the fine layers (lots of tiny ripples, barely moving)
- Lower repeat rates on broad layers (slow, gentle swells)

**For rough ocean**:
- Faster movement speeds
- Mix at least two very different scales (one big, one small)
- Slightly different directions per layer

**For rivers**:
- Movement mostly in one axis (along the river direction)
- Medium repeat rates
- Moderate speeds

## Wave crests

When multiple wave layers align at a point, their combined values can exceed a threshold — and the shader renders that spot as a **white wave crest**. This is automatic and is not a separate parameter you set. It emerges from the wave textures interacting with each other.

The appearance of wave crests depends on your wave texture choices and speeds. More chaotic movement = more frequent and scattered crests.
