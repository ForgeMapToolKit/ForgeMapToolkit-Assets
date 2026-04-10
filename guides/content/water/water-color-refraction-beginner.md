# Water Color & Refraction

This chapter covers how you control the appearance of water on your map — which color it has, how transparent it is, and how the underwater world shimmers through the surface.

---

## 1. Advanced Water Absorption

Before you touch any other value, make this decision: **Do you want to enable Advanced Water Absorption?**

This option switches water rendering from a linear to an exponential light absorption model — closer to how light physically behaves in real water.
Without the advanced water absorption, the water behaves like a semitransparent plane: the terrain beneath is always visible to the same degree at a given depth, regardless of camera angle. The result is that even deep water can look somewhat flat and uniform, because the absorption is purely depth-driven.

With advanced water absorption, the determining factor is no longer just depth — it's the total distance light travels through the water back to the camera. At a steep viewing angle (looking straight down), shallow water stays bright and turquoise. But when you tilt the camera toward the horizon, even moderately shallow terrain far away gets swallowed by the water, because the light path through the water becomes much longer. This is the behavior you would expect from real water.

![{video}](water/adv_absorption_effect.mp4)

> The video illustrates this directly: at a shallower viewing angle, the total distance light travels through the water increases — and with it, the absorption, resulting in darker water.


:::comparison
water/no_absorption.png | Not Using Advanced Water Absorption (The Legacy Way)
water/absorption.png| Using Advanced Water Absorption
:::

Enabling it internally sets the Lighting Multiplier to 2.2 and adjusts sun and ambient color to compensate — so terrain and water color remain visually unchanged. The only effect is the switch in absorption behavior.
Use Advanced Water Absorption for realistic seas or oceans. Disable it for stylized or uniformly bright water — or to keep your map compatible for games outside of Forged Alliance Forever.

> **This decision affects all subsequent values.** If you change it later, you will need to recalibrate the Water Ramp, Surface Color, and Elevation values.

---

## 2. Water Ramp

The Water Ramp is the fundamental color layer of your water. It determines which color the water has at which depth — from the surface down to the abyss.

The ramp is a texture in which the **alpha channel encodes depth**:

- **Alpha ≈ 0** → Surface (waterline)
- **Alpha = 1** → Abyss (deepest level, defined by Abyss Elevation)

> Each pixel in a texture stores four values: Red, Green, Blue — and Alpha. The Alpha channel controls opacity **(0 = fully transparent, 1 = fully opaque)**.

The **color** of each pixel is the water color at the corresponding depth. You are therefore defining a complete color gradient from shallow to deep in a single texture.

The default ramp (`/textures/engine/waterramp.dds`) goes from bright blue in shallow zones to dark deep blue in the abyss — a generic ocean look.

**How the ramp is sampled depends on whether Advanced Water Absorption is enabled — and this changes how you should design it.**

| **WITHOUT** ADV WATER ABSORPTION | **WITH** ADV WATER ABSORPTION |
|---|---|
| The water ramp color is sampled by mapping `waterDepth` directly to the x-Axis of the texture — a straightforward, predictable value. What you design in the ramp maps 1:1 to depth: a specific depth always produces a specific color, regardless of camera angle. This makes it easy to target exact colors at exact water depths. | With Advanced Water Absorption, the ramp is sampled with `waterAbsorption` instead — a derived, nonlinear value that depends on camera angle. The engine calculates how far light travels through the water back to the camera: the shallower the viewing angle, the greater the perceived absorption. |
| The ramp's alpha channel determines the opacity of the water ramp color. Some water ramps have an alpha channel that increases quickly to simulate murky water. By default it should go linearly from 0 to 1. The first pixel has to have an alpha value of 0 or the whole map will be tinted. | The ramp's alpha channel is ignored. Opacity is determined only by the calculated amount of absorption. |
| The same pixel looks the same regardless of viewing angle. | The same pixel looks darker when viewed at a flat angle than from directly above. |
| High-alpha ramp colors (deep abyss tones) are only reached at actual great depth. | High-alpha ramp colors (deep abyss tones) are reached not only at great depth, but also at moderate depth viewed from a low angle. |
| You can think of the water ramp as a color gradient from shallow to deep water. | You can think of the water ramp as a color gradient from low to high absorption. |

> **Tip**: When you start the game with diskwatch enabled, you can edit your water ramp and whenever you save it, the game will immediately load it. Use the gradient tool in e.g. GIMP together with this trick to work with super fast iterations when experimenting with the water.

![{video}](water/waterramp_adv_absorption.mp4)

As you can see in the video the rendering of the waterramp is based on the angle at which you look at it and not based on the `WaterDepth`.

> **Tip**: With Advanced Water Absorption, the ramp is sampled roughly twice as fast — meaning the same depth appears further along the ramp than without it. For example, with sea level at 20, abyss at 10, and a sea floor at 17.5, linear absorption mixes the ramp at ~25%, while exponential absorption reaches ~50% at the same point. To compensate and restore a comparable color distribution, lower your Abyss Elevation — bringing it closer to or below the sea floor level (e.g. abyss at 0) offsets the accelerated sampling. At true full depth, both modes produce the same final color; the difference is only in how quickly the ramp is traversed.

---

## 3. Surface Color and Color Lerp

`Surface Color` is an RGB color (each channel 0–2) that is applied as a tint over the entire water surface.
Think of Surface Color as a thin film floating on top of the water — like a tinted lens placed flat on the surface. Viewed from directly above (which is how the game is usually played), the entire water body appears tinted, since you're always looking through that lens. Only when viewing from the side — usually hidden behind the map border anyway — does the tint stay confined to the surface plane alone.

A neutral `(0, 0, 0)` — i.e. black — changes nothing. `(0, 2, 2)` would tint everything strongly turquoise. Surface Color works as a **horizontal global plane** — it does not distinguish between shallow and deep water. Depth-dependent variation comes exclusively from the Water Ramp. Surface Color is best treated as a fine-tuning step for global mood adjustments: making everything warmer, cooler, greener, etc.

How much Surface Color gets mixed in is determined by water depth and the **Color Lerp** setting. The engine calculates a tint intensity for each pixel based on the distance between the terrain below and the water surface — shallow areas get a weaker tint, deep areas a stronger one. ColorLerpMin and ColorLerpMax then clamp this range: Min sets a floor, so even the shallowest water carries at least some tint, while Max sets a ceiling so the tint never exceeds a certain strength regardless of depth. Think of them as the lower and upper bounds of how much Surface Color can influence the final look.

- **Below Min** → Surface Color is blended in at the Min value — always minimally present
- **Between Min and Max** → Surface Color gradually increases with depth
- **Above Max** → Surface Color is fully blended in and does not increase further

![Bild](water/color-lerp.svg)

> **Tip**: For realistic settings, Min and Max should both be set to an identical small value in combination with a black surface color. This simulates the light that gets lost when it gets reflected on the surface — units and terrain under the water line should immediately look a tiny bit darker.

> **Pixelation artifact:** If you see pixelated or blocky artifacts at the shore, set Min and Max to the same value. The Color Lerp blending is painted directly onto the water surface and can make this pixelation visible when there is a range between the two values. Use the Water Ramp for depth-based coloring instead — it is more robust for this purpose.

> It can be tempting to use the surface color to tint your water, however if you rely on this too strongly, it can become too obvious that the shore line becomes pixelated when zooming out. Edit the water ramp instead and tune down the Color Lerp if this becomes an issue.

---

## 4. Refraction Scale

`Refraction Scale` determines how strongly the terrain beneath the water surface is distorted and wobbled by the wave movement.

- `0` → no distortion, the water looks like glass — the terrain below is pixel-perfect
- `0.5` → moderate natural shimmering
- `2` → heavy distortion, dreamlike and turbulent

**Refraction only works on High Fidelity Graphics.** On Medium and Low, no distortion is calculated — the terrain beneath the water is always undistorted or not visible at all.

For realistic ocean water, small values are sufficient (`0.1 - 1`).