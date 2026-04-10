# Planets & Stars — Advanced

This guide covers the decal/planet rendering pipeline in `sky.fx` — the vertex shader math for billboard geometry, the two-pass rendering approach, and how the UV and glow systems work at the shader level.

## The Decal vertex structure

```hlsl
struct DecalVertex {
    float4 position : POSITION0;
    float2 texcoord : TEXCOORD0;
};
```

Simple: projected clip-space position and texture UV. All the interesting work happens in `DecalVS`.

## DecalVS: billboard construction

```hlsl
DecalVertex DecalVS(
    float2 corner    : POSITION0,   // one of: (-1,-1), (1,-1), (-1,1), (1,1)
    float4 position  : POSITION1,   // xyz = world pos, w = rotation angle (radians)
    float2 size      : TEXCOORD0,   // half-extents in world units
    float4 texcoord  : TEXCOORD1    // uv.xy = offset, uv.zw = size in UV space
)
```

Each planet is rendered as a quad (two triangles = four vertices). `corner` is a per-vertex constant in [-1, 1] — one of the four quad corners. The billboard is constructed entirely in the vertex shader, not in geometry.

### Step 1 — UV from texcoord region

```hlsl
vertex.texcoord = texcoord.xy + 0.5 * texcoord.zw * (corner + float2(1, 1));
vertex.texcoord.y = 1 - vertex.texcoord.y;
```

`texcoord.xy` is the UV origin of the sprite region (the `x, y` from the Lua UV table). `texcoord.zw` is the UV size of the region (the `z, w`). The expression maps the corner's [-1, 1] range to [0, 1] and scales by the region size, then shifts by the origin. The Y flip (`1 - y`) corrects for the DDS texture's top-left origin vs. the shader's bottom-left convention.

### Step 2 — In-plane rotation

```hlsl
float sine   = sin(position.w);
float cosine = cos(position.w);

corner = size * corner;  // scale corner by half-extents first
float2 r = float2(
    corner.x * cosine - corner.y * sine,
    corner.x * sine   + corner.y * cosine
);
```

`position.w` holds the rotation angle. The scaled corner is rotated by a standard 2D rotation matrix. The result `r` is the rotated, scaled offset in the 2D plane of the billboard.

### Step 3 — Camera-aligned placement

```hlsl
position.xyz = position.xyz + r.xxx * viewRight + r.yyy * viewUp;
vertex.position = mul(float4(position.xyz, 1), viewProjMatrix);
```

`viewRight` and `viewUp` are the camera's right and up vectors in world space — shader globals set by the engine each frame. By offsetting the planet's center position along these vectors by the rotated corner, the quad always faces the camera regardless of view direction. This is the standard billboard technique.

The result: a world-space quad always perpendicular to the view direction, centered at `position.xyz`, scaled by `size`, rotated by `position.w`.

![DecalVS billboard construction diagram](skybox/planets-shader-construction.svg)

## Two-pass rendering

The Decal technique uses two passes:

```hlsl
technique Decal {
    pass P0 {  // Albedo
        AlphaState( AlphaBlend_SrcAlpha_InvSrcAlpha_Write_RGB )
        VertexShader = compile vs_1_1 DecalVS();
        PixelShader  = compile ps_2_0 DecalAlbedoPS();
    }
    pass P1 {  // Glow
        AlphaState( AlphaBlend_Disable_Write_A )
        VertexShader = compile vs_1_1 DecalVS();
        PixelShader  = compile ps_2_0 DecalGlowPS();
    }
}
```

### Pass 0 — Albedo

```hlsl
float4 DecalAlbedoPS( DecalPixel pixel ) : COLOR0 {
    return tex2D(decalAlbedoSampler, pixel.texcoord);
}
```

Straightforward: sample the albedo texture at the computed UV and output RGBA. The alpha channel of the albedo texture determines transparency. `AlphaBlend_SrcAlpha_InvSrcAlpha_Write_RGB` is standard alpha compositing — only RGB is written.

### Pass 1 — Glow

```hlsl
float4 DecalGlowPS( DecalPixel pixel ) : COLOR0 {
    float4 texel = tex2D(decalGlowSampler, pixel.texcoord);
    return float4(0, 0, 0, decalGlowMultiplier * texel.a);
}
```

The glow pass outputs black RGB and a scaled alpha. `AlphaBlend_Disable_Write_A` writes only the alpha channel to the framebuffer. This alpha value is later used by the engine's post-processing pass to create bloom — pixels with high alpha in the framebuffer receive a glow halo in a separate compositing step.

`decalGlowMultiplier` is the `DecalGlowMultiplier` from your atmosphere settings. It's a global scalar — every planet on the map shares the same glow intensity. There is no per-planet glow control.

## UV coordinate system

```
texcoord.xy = UV origin (top-left of sprite in texture space, 0–1)
texcoord.zw = UV extent (width and height of sprite region, 0–1)
```

For a 2×2 grid texture (each quadrant = 0.5 × 0.5):
- Top-left sprite: `{ x=0.0, y=0.0, z=0.5, w=0.5 }`
- Top-right sprite: `{ x=0.5, y=0.0, z=0.5, w=0.5 }`
- Bottom-left sprite: `{ x=0.0, y=0.5, z=0.5, w=0.5 }`
- Bottom-right sprite: `{ x=0.5, y=0.5, z=0.5, w=0.5 }`

The Y flip in the vertex shader means the texcoord origin in the Lua table corresponds to the visual top-left of the sprite as it appears in a standard image viewer.

## Lua → shader mapping

```
Planets[i].Position { x, y, z }  → position.xyz (world space center)
Planets[i].Rotation               → position.w   (radians, 0–2π)
Planets[i].Scale    { x, y }      → size         (half-extents × 2 = full size)
Planets[i].Uv       { x, y, z, w }→ texcoord     (origin + extent)
```

Note: `Scale` in the Lua table is the **full** width and height of the sprite, not half-extents. The shader multiplies `corner` (which is in [-1, 1]) by `size` directly — so `size` acts as a half-extent internally. This means the Lua Scale value is halved before being passed as `size` to the vertex shader.

Confirm this in your specific generator implementation — it depends on how the Lua table values are transformed before being submitted as vertex data.

## Rendering state shared by both passes

```hlsl
CullMode = CW;
ZWriteEnable = false;
ZEnable = false;
```

Same as all other sky techniques: no depth testing, no depth writing, CW culling (only inner face visible). Draw order relative to the atmosphere and cirrus passes is determined by the engine's technique invocation order — planets are drawn after the atmosphere base but the exact order relative to cirrus depends on the engine's draw list.

## Stars as batched decals

Stars are not a separate rendering technique — they are regular Planets entries with small Scale values. The generator places them as individual entries in the Planets array. Each star is a separate quad rendered through the same `Decal` technique.

Performance implication: each planet/star is a separate draw call (or at minimum a separate vertex batch entry). Hundreds of stars are viable; thousands may cause CPU-side batching overhead depending on the engine version.
