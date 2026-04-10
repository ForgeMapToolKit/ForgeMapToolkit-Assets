# Cirrus Clouds — Advanced

This guide walks through the cirrus rendering pipeline in `sky.fx` — from UV computation in the vertex shader to the four-layer multiplication in the pixel shader.

## The Cirrus struct

```hlsl
struct Cirrus {
    float2 frequency;
    float1 speed;
    float2 direction;
};

Cirrus aCirrus[CIRRUS_LAYER_COUNT];  // CIRRUS_LAYER_COUNT = 4
```

Four instances of this struct are passed as shader globals. Each holds the complete description of one cloud layer.

## UV computation: `computeCirrusCoord`

All UV computation happens per-vertex in `DomeVS`, calling `computeCirrusCoord` once per layer:

```hlsl
float2 computeCirrusCoord( float time, float2 position, Cirrus cirrus )
{
    float2 direction = normalize(cirrus.direction);

    float2x2 R = float2x2(
        float2( direction.x,  direction.y),
        float2( direction.y, -direction.x)
    );
    position = mul(position, R);

    return cirrus.frequency * ( position - time * cirrus.speed * direction );
}
```

### What this does step by step

**`direction = normalize(cirrus.direction)`** — The direction vector is normalized regardless of what you pass in. Unnormalized directions still work but `speed` will be incorrect — the effective speed scales with vector magnitude.

**The rotation matrix R:**

```
R = | dx   dy |
    | dy  -dx |
```

This is a 2×2 rotation matrix that aligns the coordinate system with the direction vector. The first row is the direction itself (forward axis), the second row is the perpendicular (right axis, with the Y component negated for a right-handed rotation).

Applying `mul(position, R)` rotates the dome surface's XZ position into a new space where the layer's movement direction is always "forward" along one axis. This ensures the scrolling is always along the direction vector regardless of compass orientation.

**`cirrus.frequency * ( position - time * cirrus.speed * direction )`**

After rotation, the position is offset by `time * speed * direction` — this is the scroll. Each frame, the UV shifts by a small amount along the direction axis, creating continuous motion. The frequency scales the entire UV — higher frequency tiles the texture more, producing smaller details.

Note that `direction` here is in the rotated space, meaning the scroll is always axis-aligned after rotation — this avoids diagonal UV drift artifacts at extreme angles.

![computeCirrusCoord UV rotation and scroll diagram](skybox/cirrus-uv-diagram.svg)

## Vertex shader: packing four UVs

`DomeVS` calls `computeCirrusCoord` four times and packs the results into two `float4` texcoord registers:

```hlsl
vertex.texcoord0.xy = computeCirrusCoord(time, position.xz, aCirrus[0]);
vertex.texcoord0.zw = computeCirrusCoord(time, position.xz, aCirrus[1]);
vertex.texcoord1.xy = computeCirrusCoord(time, position.xz, aCirrus[2]);
vertex.texcoord1.zw = computeCirrusCoord(time, position.xz, aCirrus[3]);
```

Each layer's 2D UV fits into half a float4. The packing is xy/zw within two registers — a common optimization for vs_1_1 which has limited output interpolant slots.

`time` is computed as:
```hlsl
float time = (float) tick + interpolant;
```

`tick` is an integer frame counter, `interpolant` is a sub-frame fractional value. Together they provide smooth sub-frame UV interpolation without floating point precision loss from a large accumulated float.

## Pixel shader: CirrusPS

```hlsl
float4 CirrusPS( DomePixel pixel ) : COLOR0
{
    float c0 = tex2D(cirrusSampler, pixel.texcoord0.xy).r;
    float c1 = tex2D(cirrusSampler, pixel.texcoord0.zw).g;
    float c2 = tex2D(cirrusSampler, pixel.texcoord1.xy).b;
    float c3 = tex2D(cirrusSampler, pixel.texcoord1.zw).a;

    float alpha = cirrusMultiplier * c0 * c1 * c2 * c3;

    return float4(cirrusColor, alpha);
}
```

### Channel separation

All four layers sample the **same texture** (`cirrusSampler`) but read **different channels**: `.r`, `.g`, `.b`, `.a`. This means a single 4-channel DDS texture encodes four independent noise patterns. The texture needs to be authored with independent noise in each channel — common in FBM (Fractal Brownian Motion) noise atlases.

### The multiplication model

```
alpha = cirrusMultiplier × c0 × c1 × c2 × c3
```

This is a product of four values each in [0, 1]. The product is only high when all four are simultaneously high at the same texel. The statistical probability of all four being high at the same point decreases exponentially with more layers, which produces sparse, high-contrast cloud wisps from continuous noise.

The mathematical behavior: if each layer has mean value μ, the product has mean μ⁴. For μ = 0.5, the product mean is 0.0625 — most of the dome will be near-transparent, with occasional bright wisps where all four layers coincide.

`cirrusMultiplier` linearly scales the final alpha. Values above 1/(μ⁴) will start saturating the alpha to 1.0 over large areas, creating a uniform overcast rather than discrete wisps.

![CirrusPS multiplication diagram](skybox/cirrus-multiplication.svg)

### Color output

```hlsl
return float4(cirrusColor, alpha);
```

The RGB output is the constant `cirrusColor` — the same color everywhere on the cloud layer. Only the alpha (opacity) varies per pixel. The technique renders with:

```hlsl
AlphaState( AlphaBlend_SrcAlpha_InvSrcAlpha_Write_RGB )
```

Standard alpha blend: `result = src.rgb × src.a + dst.rgb × (1 - src.a)`. Dense cirrus (alpha near 1) fully replaces the atmosphere color with `cirrusColor`. Sparse areas let the atmosphere gradient show through.

## Rendering state and draw order

```hlsl
technique Cirrus {
    pass P0 {
        CullMode = CW;
        AlphaState( AlphaBlend_SrcAlpha_InvSrcAlpha_Write_RGB );
        ZWriteEnable = false;
        ZEnable = false;
        VertexShader = compile vs_1_1 DomeVS();
        PixelShader  = compile ps_2_0 CirrusPS();
    }
}
```

Cirrus uses the same dome mesh as the atmosphere but renders after it (in a separate draw call). The atmosphere fills the dome first with opaque color; cirrus blends on top using standard SrcAlpha blending. Because `ZEnable = false`, depth order is purely determined by draw call sequence in the engine's render list.

## Lua → shader mapping

```
CirrusMultiplier        → cirrusMultiplier
CirrusColor { r,g,b }   → cirrusColor (float3)
CirrusLayers[i].frequency → aCirrus[i].frequency (float2)
CirrusLayers[i].Speed     → aCirrus[i].speed
CirrusLayers[i].Direction → aCirrus[i].direction (float2, renormalized in shader)
```

Direction vectors do not need to be unit vectors in the Lua table — `computeCirrusCoord` normalizes them. However, the effective scroll speed depends only on `speed`, not direction magnitude, after normalization.
