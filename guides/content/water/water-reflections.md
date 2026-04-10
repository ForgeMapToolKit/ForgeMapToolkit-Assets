# Water Reflections — Advanced

## Reflection pipeline in HighFidelityPS

```hlsl
// Reflection ray from surface normal
float3 R = reflect(-viewVector, N);

// Unit reflections: approximate using refraction screenPos
float4 unitReflections = tex2D(ReflectionSampler, refractionPos);

// Sky via cubemap
float4 skyReflection = texCUBE(SkySampler, R);

// Blend: unit reflection masks out sky where units are present
float3 reflections = lerp(skyReflection.rgb, unitReflections.rgb,
    saturate(unitReflections.a));
```

The unit reflection uses `refractionPos` (the wave-distorted screen coordinate) as an approximation — the engine cannot trace which part of a unit's reflection ray would hit the unit. This approximation works acceptably for units that are near the camera but degrades at steep angles.

## Fresnel in the shader

FresnelBias and FresnelPower from the map file are **not used**. The shader uses its own hardcoded Schlick approximation:

```hlsl
float FresnelSchlick(float cosTheta, float F0) {
    return F0 + (1.0 - F0) * pow(1.0 - cosTheta, 5.0);
}

float NDotV = saturate(dot(viewVector, N));
float fresnel = FresnelSchlick(NDotV, 0.08);  // F0 = 0.08 hardcoded
```

`F0 = 0.08` corresponds to a water-like dielectric with an index of refraction around 1.33 — physically accurate for water. The resulting fresnel value is used here:

```hlsl
if (skyreflectionAmount == 1.5)
    skyreflectionAmount = 1.0;  // legacy default override

float3 water = lerp(refractedPixels, reflections,
    saturate(fresnel * skyreflectionAmount));
```

The `== 1.5` check is a backwards-compatibility hack: old maps exported `SkyReflection = 1.5` as a default, which was too high. The shader detects this specific value and substitutes `1.0`.

![Fresnel angle diagram](water/reflections-fresnel.svg)

## Controlling reflection strength

`skyreflectionAmount` (= `SkyReflection` from map file) is the primary scalar multiplier on sky reflection strength. It multiplies the Fresnel value before the lerp:

- `1.0` → physically accurate Fresnel blend.
- `> 1.0` → artificially boosts reflectivity, making water more mirror-like at non-glancing angles.
- `< 1.0` → suppresses reflections, useful for murky or foam-heavy water.

`unitReflectionAmount` (`UnitReflection`) controls the strength of unit reflections on the water surface. Increasing it makes units and buildings reflect more prominently in the water near them.

## Cubemap sampling

```hlsl
samplerCUBE SkySampler = sampler_state
{
    Texture   = <SkyMap>;
    MipFilter = LINEAR;
    MinFilter = LINEAR;
    MagFilter = LINEAR;
    AddressU  = WRAP; AddressV = WRAP; AddressW = WRAP;
};

float4 skyReflection = texCUBE(SkySampler, R);
```

`R` is the view-reflected ray using the combined wave normal `N`. Because `N` changes with wave animation, the cubemap reflection shifts and shimmers naturally. The cubemap is not screen-space — it's a static texture sampled by direction, so it doesn't show other parts of the terrain.

## What FresnelBias / FresnelPower actually do: nothing

From `water2.fx`:
```hlsl
// fresnel parameters
// both are unused by the shaders
float fresnelBias = 0.1;
float fresnelPower = 1.5;
```

These are declared as shader globals but never referenced in any function or technique. Setting them in the map file writes values that are parsed and discarded.
