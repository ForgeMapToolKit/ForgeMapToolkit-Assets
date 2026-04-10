# Atmosphere — Advanced

This guide walks through the atmosphere rendering code in `sky.fx` and explains exactly how each parameter maps to shader behavior.

## The dome mesh

The sky dome is a hemisphere of triangles. Each vertex carries two attributes beyond its 3D position:

```hlsl
struct DomeVertex {
    float4 position   : POSITION0;
    float1 elevation  : TEXCOORD0;   // world-space Y of this vertex
    float1 theta      : TEXCOORD1;   // horizontal angle around the dome
    float4 texcoord0  : TEXCOORD2;   // cirrus UV pair 0+1
    float4 texcoord1  : TEXCOORD3;   // cirrus UV pair 2+3
};
```

`elevation` is the raw Y position of the dome vertex in world space. `theta` is the azimuth angle (0 to TWO_PI), used by the horizon lookup texture.

The vertex shader (`DomeVS`) computes cirrus UV coordinates and passes everything through. The atmosphere pixel shader only uses `elevation` and `theta`.

## AtmospherePS — the full gradient computation

```hlsl
float4 AtmospherePS( DomePixel pixel ) : COLOR0
{
    float th = INV_TWO_PI * clamp(pixel.theta, 0, TWO_PI);
    float tv = clamp(
        (pixel.elevation - horizonBegin) / (horizonEnd - horizonBegin),
        0.0, 1.0
    );
    float t = tex2D(horizonLookupSampler, float2(th, 0.25)).a
            * tex2D(horizonLookupSampler, float2(tv, 0.75)).a;

    return float4(lerp(horizonColor, skyColor, 1 - t.rrr).rgb, 0);
}
```

### Step by step

**`th`** normalizes the azimuth theta from [0, TWO_PI] to [0, 1]. This is the U coordinate for a horizontal lookup.

**`tv`** maps the vertex elevation linearly from `[horizonBegin, horizonEnd]` to `[0, 1]`, clamped. This is the V coordinate for the vertical lookup.

```
tv = (elevation - horizonBegin) / (horizonEnd - horizonBegin)
```

- When `elevation == horizonBegin`: `tv = 0` → pure horizon color
- When `elevation == horizonEnd`: `tv = 1` → pure zenith color
- Below `horizonBegin` or above `horizonEnd`: clamped

**`horizonLookup`** is a 1D-ish texture sampled at two different V coordinates (0.25 for horizontal, 0.75 for vertical). Its alpha channel encodes a remap curve. The two alpha values are multiplied together:

```hlsl
float t = horizontalLookup.a * verticalLookup.a;
```

This allows the horizon gradient to vary by azimuth — so one side of the sky can look different from another. In practice, most maps use a uniform lookup texture and this has no visible directional effect.

**Final lerp:** `lerp(horizonColor, skyColor, 1 - t)`. Note the `1 - t`: when `t` is high (deep zenith), `1 - t` is low → result is closer to `horizonColor`. When `t` is low (near horizon), `1 - t` is high → result is closer to `skyColor`.

This is counterintuitive — the variable name `t` acts as a "horizon-ness" value, not a "zenith-ness" value. The lerp direction is inverted.

![AtmospherePS data flow diagram](skybox/atmosphere-shader-flow.svg)

## HorizonHeight vs horizonBegin

In the Lua skybox table, `HorizonHeight` maps to `horizonBegin` in the shader and `ZenithHeight` maps to `horizonEnd`. The naming difference is a legacy artifact.

```
HorizonHeight → horizonBegin  (where gradient starts)
ZenithHeight  → horizonEnd    (where gradient ends, fully zenith color)
```

## The lookup texture's role

`horizonLookup` is not configurable from the map — it's a fixed engine texture. Its alpha channel at V=0.25 and V=0.75 provides two independent ramp curves. The product `t = lookup(th, 0.25).a × lookup(tv, 0.75).a` creates a non-linear blend that can produce soft horizon glows.

If you need a strictly linear gradient, the lookup texture's alpha must be linear itself (which the default engine texture approximately is).

## Rendering state

```hlsl
technique Atmosphere {
    pass P0 {
        CullMode = CW;
        AlphaState( AlphaBlend_Disable_Write_RGB );
        ZWriteEnable = false;
        ZEnable = false;
    }
}
```

Key points:
- **ZEnable = false** — the dome ignores the depth buffer entirely. It always renders behind everything.
- **ZWriteEnable = false** — it writes nothing to the depth buffer. The rest of the scene draws on top.
- **CullMode = CW** — the dome is only visible from inside. Clockwise winding is culled, meaning only the inner surface is rendered to the player inside the dome.
- **AlphaBlend_Disable_Write_RGB** — atmosphere is fully opaque, writes directly to the RGB framebuffer with no blending.

## Scale and SubtractHeight

`Scale` is the dome radius. It's passed to the engine as a transform applied to the dome mesh. Larger values push the dome further away.

`SubtractHeight` offsets the dome geometry downward along Y. A value of `1.2566` (≈ 2π/5) clips the bottom of the dome below the terrain plane, preventing the player from seeing the raw bottom edge of the dome mesh.

## SubdivisionsAxis and SubdivisionsHeight

These control dome tessellation. Both default to 64. The dome has `SubdivisionsAxis` segments around its circumference and `SubdivisionsHeight` rings of segments from base to apex. Increasing them only makes sense if you see visible faceting on low-end hardware — the default is overkill for the gradient which has no high-frequency detail.

## DecalGlowMultiplier

```hlsl
float4 DecalGlowPS( DecalPixel pixel ) : COLOR0 {
    float4 texel = tex2D(decalGlowSampler, pixel.texcoord);
    return float4(0, 0, 0, decalGlowMultiplier * texel.a);
}
```

The glow pass writes only to the alpha channel (`Write_A`). The RGB output is black. The glow effect is created by writing `decalGlowMultiplier × texture.alpha` into the framebuffer alpha, which subsequent compositing passes use to create bloom-like effects. Lower values = less glow. The rendering technique is:

```hlsl
AlphaState( AlphaBlend_Disable_Write_A )
```

This pass is separate from the albedo pass (which writes RGB only). Two passes together form the complete decal/planet rendering.
