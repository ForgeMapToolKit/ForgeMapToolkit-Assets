# Water Overview — Advanced

## File format structure

Water data is stored in the binary `.scmap` file. The `WaterShader.cs` loader reads the water block in this order:

```
HasWater          : byte (0 or 1)
Elevation         : float32
ElevationDeep     : float32
ElevationAbyss    : float32
SurfaceColor      : Vector3 (3× float32)
ColorLerp         : Vector2 (2× float32)
RefractionScale   : float32
FresnelBias       : float32   ← unused by shader
FresnelPower      : float32   ← unused by shader
UnitReflection    : float32
SkyReflection     : float32
SunShininess      : float32
SunStrength       : float32
SunDirection      : Vector3
SunColor          : Vector3
SunReflection     : float32   
SunGlow           : float32   
TexPathCubemap    : null-terminated string
TexPathWaterRamp  : null-terminated string
NormalRepeat[0..3]: 4× float32  (all four repeat rates, then wave texture blocks follow)
WaveTexture[0..3] : 4× WaveTexture structs
```

Note: `HasWater = false` does **not** skip the elevation floats. The loader reads them regardless and applies defaults if the values are ≤ 0. This means elevation data is always present in the file, even on dry maps. Nonetheless, those vlaues doesnt change anything about the map.

![Binary read order diagram](water/overview-binary.svg)

## Fidelity levels

`water2.fx` defines three techniques under `abstractTechnique = "TWater"`:

| Technique | Fidelity | Pixel Shader | What renders |
|---|---|---|---|
| `Water_LowFidelity` | `0x00` | ps_2_0 | Flat color from `UtilityTextureC.g`, alpha-blended. Second pass adds wave crests via normal map alpha. |
| `Water_MedFidelity` | `0x01` | ps_2_0 | Same as low but uses `waterColorLowFi` constant instead of the hardcoded blue. Wave crest pass identical. |
| `Water_HighFidelity` | `0x02` | ps_2_a | Full deferred-style: refraction, reflection, Fresnel, sun specular, foam, shadow. |

The engine selects the technique automatically based on graphics settings. Map data is only meaningful for High Fidelity.


