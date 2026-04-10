# Water Color & Refraction — Advanced

## Surface color in the shader

`waterColor` is the `SurfaceColor` value from the map file, passed into the High Fidelity pixel shader as a `float3`. It's applied here:

```hlsl
float factor = clamp(waterDepth, waterLerp.x, waterLerp.y);
refractedPixels.rgb = lerp(refractedPixels.rgb, waterColor, factor);
```

`waterDepth` is sampled from `UtilityTextureC.g` (the green channel of the utility texture). The `clamp` maps the depth value into the `[waterLerp.x, waterLerp.y]` range, and `lerp` uses this as the blend factor between the refracted scene and the surface color.

Practical implications:
- At `waterDepth < waterLerp.x`: terrain is fully visible, surface color has no contribution.
- At `waterDepth > waterLerp.y`: terrain is fully replaced by `waterColor`.
- The transition between them is linear.

## ColorLerp calibration

`ColorLerp` maps directly to `waterLerp`. The depth values in `UtilityTextureC.g` are engine-generated and normalized — typically 0 at the waterline and approaching 1 in deep areas. To see full water color at medium depth, set `waterLerp.y` around `0.3–0.5`. Very low values (e.g. `0.064` default) mean the water color is fully applied even at slight depth.

## Refraction pipeline

```hlsl
// unaltered background (behind water)
float4 backGroundPixels = tex2D(RefractionSampler, screenPos);

// mask: units above water surface (multiplied out)
float mask = saturate(backGroundPixels.a * 255);

// distorted sample using wave normals and depth
float2 refractionPos = screenPos;
refractionPos -= sqrt(waterDepth) * refractionScale * N.xz * OneOverW;
float4 refractedPixels = tex2D(RefractionSampler, refractionPos);

// exclude unit alpha above waterline from refraction
refractedPixels.rgb = lerp(refractedPixels, backGroundPixels,
    saturate(refractedPixels.a * 255)).rgb;
```

Key points:
- The distortion offset is `sqrt(waterDepth) * refractionScale * N.xz`. The `sqrt` means shallow areas refract less than deep ones even with the same wave amplitude.
- `N.xz` is the combined normal from all four wave layers — so refraction distortion follows wave orientation.
- `OneOverW` is the perspective correction factor from clip space.
- The unit-above-waterline exclusion (`refractedPixels.a * 255`) is a workaround for unit shaders writing alpha into the refraction buffer.

![Refraction pipeline diagram](water/color-refraction-pipeline.svg)

## WaterRamp texture

`TexPathWaterRamp` is referenced in the C# loader but is **not sampled in water2.fx** in the High Fidelity pass. It's used by other engine systems (possibly the legacy terrain blending or waterline edge effects). In `water2.fx` the depth coloring is done purely via the `lerp(refractedPixels, waterColor, factor)` formula above.

### Ramp texture format

The **alpha channel** encodes depth; the **color** encodes the water color at that depth. For stable results the color should be uniform and the alpha should increase linearly from 0 to 1. The first pixel must have alpha = 0 — otherwise the entire map receives a color tint.

A color gradient is also valid for artistic effects, but the alpha linearity constraint on the first pixel always applies.

## Advanced water absorption (exponential mode)

FAF extended the shader with **exponential light absorption**, which is physically more correct than the original linear model. It is controlled via the lighting multiplier:

- Lighting multiplier **< 2.2** → original linear absorption
- Lighting multiplier **≥ 2.2** → exponential absorption enabled

When switching to exponential mode:
- Reduce sun and ambient color to avoid over-brightening the scene
- **Double the height distance** between the surface elevation and the abyss elevation — the absorption increases faster under exponential falloff, so the old depth values will look too dark without this adjustment

## Low/Medium fidelity color

For Low and Medium, the color isn't from the map at all:

```hlsl
// Low:
return float4(0.1, 0.5, 2.0, alpha);  // hardcoded blue

// Medium:
float3 waterColorLowFi = float3(0.7647, 0.8784, 0.9647);  // shader constant
return float4(waterColorLowFi, alpha);
```

Your `SurfaceColor` setting has zero effect on Low and Medium fidelity rendering.
