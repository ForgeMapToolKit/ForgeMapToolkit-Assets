# Water Waves — Advanced

## Vertex shader: UV computation

All four wave layer UVs are computed in the vertex shader (`WaterVS`) and passed to the pixel shader:

```hlsl
// Each layer i:
TexCoord[i] = (WorldPos.xz * NormalRepeat[i])
            + (Time * NormalMovement[i].xy);
```

`NormalRepeat` scales the UV — a higher value tiles the texture more frequently. `NormalMovement` is added each frame scaled by elapsed time, creating continuous scrolling. There is no physics — the UV drifts linearly at constant speed.

![UV scrolling diagram](water/waves-uv.svg)

## Normal map blending in the pixel shader

In `HighFidelityPS`, the four normal samples are fetched and combined:

```hlsl
float3 N0 = tex2D(WaveNormalSampler0, TexCoord0).xyz * 2 - 1;
float3 N1 = tex2D(WaveNormalSampler1, TexCoord1).xyz * 2 - 1;
float3 N2 = tex2D(WaveNormalSampler2, TexCoord2).xyz * 2 - 1;
float3 N3 = tex2D(WaveNormalSampler3, TexCoord3).xyz * 2 - 1;
float3 N  = normalize(N0 + N1 + N2 + N3);
```

The four normals are summed and renormalized. This is a simple additive blend — not a fancy normal-blending algorithm. The result is the per-pixel water surface normal used for all subsequent lighting, reflection, and refraction calculations.

## Wave crest threshold

Wave crests are rendered in a second pass. The alpha channel of the wave normal texture encodes the wave height. When the summed alpha exceeds `WaterShaderConstants.CrestThreshold`, the shader blends in the white crest color:

```hlsl
float crest = saturate((N0.a + N1.a + N2.a + N3.a) - CrestThreshold);
color = lerp(color, WaterCrestColor, crest);
```

`CrestThreshold` is a compiled-in constant — it is not an editable map parameter. You affect crest density indirectly through wave speed and NormalRepeat choices.

## Optimization notes

All four wave layers are always sampled — there is no LOD system that skips layers at a distance. Performance impact is constant. The cost is primarily texture bandwidth (four dependent texture reads per pixel). Using the same texture for multiple layers (different UVs only) does not reduce bandwidth since each layer uses a separate sampler state.

## Higher quality wave textures

FAF provides higher quality wave normal maps in the `textures/engine` directory inside the `textures.nx2` archive. These are drop-in replacements for the default engine textures and produce better results at High fidelity. Unpack the archive to access them.
