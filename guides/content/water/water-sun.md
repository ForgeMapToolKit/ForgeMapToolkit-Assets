# Water Sun & Specular — Advanced

## Sun reflection computation

The High Fidelity shader uses a full PBR microfacet BRDF for the sun specular, not a simple Phong or Blinn-Phong model:

```hlsl
float3 calculateSunReflection(float3 R, float3 v, float3 n) {
    float3 color = 0;
    float roughness = max(1 - SunShininess / 200.0, 0.01);
    float facingSpecular = 0.08;

    float3 l = -SunDirection;
    float3 h = normalize(v + l);
    float nDotL = max(dot(n, l), 0.0);
    float nDotV = abs(dot(n, v)) + 0.001;

    float3 F = FresnelSchlick(max(dot(h, v), 0.0), facingSpecular).xxx;
    float NDF = NormalDistribution(n, h, roughness);
    float G = GeometrySmith(n, nDotV, l, roughness);

    float3 numerator = PI * NDF * G * F;
    float denominator = 4.0 * nDotV * nDotL + 0.0001;
    float3 reflected = numerator / denominator;
    color = reflected * SunColor * nDotL;
    return color;
}
```

This is the Cook-Torrance BRDF: NDF (GGX normal distribution), G (Smith geometry term), F (Schlick Fresnel). `facingSpecular = 0.08` matches the reflection Fresnel F0 — both are calibrated for water.

## SunShininess → roughness mapping

```hlsl
float roughness = max(1 - SunShininess / 200.0, 0.01);
```

| SunShininess | roughness |
|---|---|
| 0 | 1.0 (fully rough) |
| 80 | 0.6 |
| 150 | 0.25 |
| 200 | 0.01 (nearly mirror) |

Note the clamp at `0.01` — setting `SunShininess > 200` doesn't make roughness go negative. The effective ceiling for shininess is 200.

![BRDF terms diagram](water/sun-brdf.svg)

## SunStrength application

```hlsl
// sun shouldn't be visible where unit reflection is
sunReflection *= (1 - saturate(unitReflections.a * 4));
// terrain shadow via UtilityTextureC red channel
sunReflection *= waterTexture.r;
water += sunReflection;
```

`SunStrength` from the map multiplies `SunColor` before the BRDF — so it's a pre-multiplier on the light color, not a post-process scale. The `waterTexture.r` term (red channel of `UtilityTextureC`) acts as a per-pixel shadow mask: painting dark values into the red channel suppresses sun specular at those locations.

## Unused parameters

From the shader source:
```hlsl
// unused by the shaders
float SunGlow;
```

`SunGlow` is declared as a global but not referenced in any technique. `SunReflection` however **is** functional — it scales how strongly the sun color reflects on the water surface, acting as a multiplier on top of the BRDF result. The `SunStrength` parameter from WaterShader.cs maps to `SunColor` via the C# loader's scaling before writing, but confirm this in your specific loader implementation.

## SunDirection convention

The shader uses `-SunDirection` as the light vector `l`:
```hlsl
float3 l = -SunDirection;
```

So `SunDirection` in the map file points **from** the sun **toward** the scene (the direction light travels), not the standard "direction to light source" convention. The `WaterShader.cs` default `(0.099, -0.963, 0.252)` points mostly downward — the sun is roughly overhead, light hitting the surface steeply.
