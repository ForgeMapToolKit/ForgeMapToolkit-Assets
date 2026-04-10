# Atmosphere

The atmosphere is the most fundamental part of designing any skybox. Before clouds, before planets, before anything else — there is a gradient stretching from the horizon to the top of the dome. Get this right and your sky already feels like a place.

## The Two Colors

Everything starts with two colors.

**Horizon Color** is fully applied at the `HorizonHeight` position. 

**Zenith Color** is fully applied at `ZenithHeight` and above. Between those two points, the engine draws a smooth linear blend. Every sky you've seen in the game is built on exactly this.

> **Tip:** Colors use linear RGB values between **0 and 2**, not 0–255.

## The Two Heights

**Horizon Height** marks where the dome begins and where the Horizon Color sits at full intensity.

**Zenith Height** marks where the gradient ends and the Zenith Color takes over completely.

Setting `HorizonHeight` to a negative value pushes the horizon color below the visible area. This is useful when you want a long, smooth gradient while still seeing the Zenith Color fully applied at the top — instead of raising `ZenithHeight` further, you lower the other end.

## Example: Permafrost Dawn

`HorizonHeight = -50` and `ZenithHeight = 350`. The Horizon Color is a muted rose-pink `(0.52, 0.28, 0.38)` that begins below the visible skyline to create a smoother gradient. The Zenith Color is a deep cold purple-black `(0.06, 0.04, 0.12)` that dominates the upper dome, giving the sky its pre-dawn stillness.

![](skybox/Atmosphere/atmosphere-gradient.svg)

> Note that the image is not to scale with the in-game rendering. 
:::html skybox/Atmosphere/atmosphere_gradient.html ::: 
