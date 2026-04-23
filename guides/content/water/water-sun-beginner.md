# Water tab — sun & specular

When sunlight hits a wavy surface, it creates concentrated bright spots that move and shimmer — the specular reflection. The three parameters in the Water tab control how the water responds to that light.

> **Depends on the Lighting tab:** The sun's direction and base intensity (`SunDirection`, `SunStrength`) are set in the Lighting tab and affect the entire map. If those are not configured, nothing here will be visible — the Water tab only controls how the water reacts. *(Lighting tab guide coming soon.)*

---

## How to find the right values

Because the editor shows a live preview, the most effective approach is to work by feel rather than by memorising numbers. The workflow for each parameter is the same:

1. Push the value to an extreme so you can clearly see what it does.
2. Dial it back toward something that fits your map's mood.
3. Adjust the other parameters to compensate — they interact.

Start with `SunShininess` first, since it has the most visible effect. Then set `SunColor` to match the atmosphere you want. Use `SunReflection` last, as a final brightness trim.

---

## SunColor

The color of the specular highlight on the surface. Think of it as the color of the light source as seen by the water — not the color of the water itself.

**How to dial it in:** Start with a neutral white `(1, 1, 1)` to see the highlight clearly. Then shift toward the color temperature of your scene: warm orange for afternoon light, cool blue-white for overcast conditions. The value does not need to exactly match your skybox, but a mismatched color temperature — warm sky, cold water highlight — will look subtly wrong.

| Condition | Approximate color |
|---|---|
| Clear midday | `1, 1, 1` |
| Golden hour / late afternoon | `0.52, 0.47, 0.35` |
| Overcast | `0.7, 0.75, 0.8` |
| Arctic / icy | `0.6, 0.7, 1` |

---

## SunShininess

Controls the size and sharpness of the highlight. A low value spreads it into a wide, soft shimmer across a large area of the surface. A high value tightens it into a hard, concentrated point.

![SunShininess diagram](water/sun-shininess.svg)

What it really controls is how the water surface responds to a narrow light source. Rough, choppy water scatters the reflection in all directions — a wide, soft highlight. Calm, glassy water bounces light in a tight cone — a hard, small point. The parameter is essentially a stand-in for surface roughness.


:::comparison
water/shininess_10.png | Sun Shininess 10: scattered across the surface
water/shininess_30.png | Sun Shininess 30: wide shimmer, softer edges
:::

:::comparison
water/shininess_50.png | Sun Shininess 50: tighter band of highlights
water/shininess_80.png | Sun Shininess 80: concentrated, smaller points
:::

**How to dial it in:** Set the value very low (around 10) and observe the wide shimmer. Then raise it slowly until the highlight feels right for the surface you want. Lower values suit choppy or wind-driven surfaces; higher values suit calm, undisturbed water.

---

## SunReflection

A direct multiplier on the final brightness of the sun highlight. Unlike `SunStrength` in the Lighting tab — which affects the whole BRDF calculation — this parameter is applied at the very end, on top of everything else. It is a simple brightness scale.

- Too low: the sun highlight is so dim it disappears into the water color.
- Too high: the highlight blooms into an overexposed white patch.


:::comparison
water/reflection_0.1.png | SunReflection = 0.1 — highlight barely visible
water/reflection_5.png | SunReflection = 5 — highlight overexposed
:::

**How to dial it in:** With `SunColor` and `SunShininess` already set, use `SunReflection` to match the overall brightness to your lighting conditions. Overcast maps generally want a lower value. Tropical or desert scenes can push it higher. If the highlight looks burnt out, reduce it. If the water looks flat and matte despite a strong `SunStrength` in the Lighting tab, raise it.



