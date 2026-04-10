# Gaea Tutorial: Creating Map-Wide Assets

With terrain generated, masks defined, and a texture design in place, the next step is producing the *map-wide assets* that bring everything together visually. These are large decals — each covering the entire playable area — that layer on top of the stratum-based textures and add lighting, surface detail, and large-scale colour that tiled textures alone cannot provide.

This tutorial covers three such assets:

- **The albedo decal** — map-wide colour and ambient occlusion
- **The normal-map decal** — large-scale surface normals
- **The shadow decal** — baked directional lighting

> This tutorial assumes you have completed the tutorials on heightmap generation, terrain masks, and texturing. The texture design built in the texturing tutorial is the starting point here.

> When specific nodes are referenced, they are highlighted like this: `Node`. Specific parameters are written like this: `Slope, 30, 90, 0`, meaning a `Slope` node with Min 30, Max 90, Falloff 0.

---

## What Are Map-Wide Decals?

The FAF editor applies textures through tiled stratum layers exposed by masks. These tiled textures repeat across the whole map and achieve high per-pixel density — but they cannot encode specific lighting, large-scale colour gradients, or ambient occlusion that reacts to the actual shape of the terrain. Map-wide decals fill this gap.

![mapwide_concept.svg](/images/mapping/gaea/mapwide/mapwide_concept.svg)
> *Figure 1: The three decal types and how they stack over the tiled stratum textures.*

Each decal type serves a distinct role:

| Decal | What it adds | Produced with |
|---|---|---|
| Albedo | Large-scale colour, AO, staining | Colour nodes + `AO` |
| Normal map | Macro-scale surface normals | `Normal Map` node |
| Shadow | Baked directional lighting | `Light` node |

The three are used together in the FAF editor as separate decal layers. Their combined effect gives the map a sense of depth, coherent lighting, and colour that feels grounded rather than uniformly tiled.

---

## The Resolution Problem

Gaea recalculates terrain procedurally at each render resolution. A heightmap rendered at 1k is not pixel-identical to one rendered at 2k — terrain features shift slightly, erosion details change. If you render your heightmap at one resolution and your decals at a higher resolution for extra detail, you will observe a spatial mismatch between the two.

**The clean solution:** render all assets at the same resolution.

This means the albedo decal is limited to the same resolution as your heightmap. For a 10 km map (513 px heightmap), the decal is effectively 512 px. At this resolution, fine texture detail is not meaningful — use the decal for broad colour gradients, ambient occlusion, and large-scale staining. Leave close-range surface quality to the tiled textures.

> If you have a Gaea license above Indie tier, you can work at 2k or 4k. The resolution mismatch concern remains — always render heightmap and decals from the same project at the same resolution.

---

## The Albedo Decal

### What It Does

The albedo decal is placed on top of the tiled stratum textures as a large colour image. It can carry:

- **Ambient occlusion** — darkening valleys and concavities for perceived depth
- **Large-scale colour variation** — gradients that follow the terrain's major elevation zones
- **Staining effects** — waterline marks, dust deposits, snow-line variation

It works best as a *support* layer rather than a replacement for tiled textures. A well-designed albedo decal with well-chosen stratum textures produces a result that neither could achieve alone.

### Producing the Albedo Decal in Gaea

The albedo decal is simply the **texture design** from the texturing tutorial, exported at the correct resolution and with ambient occlusion baked in.

**Step 1: Finalise the texture design**
Your stacked `Combine`/`QuickColor`/`SatMap` graph from the texturing tutorial is the starting point. If not already done, complete the colour design until satisfied.

**Step 2: Add ambient occlusion**
Add an `AO` (Ambient Occlusion) node connected to your heightmap. This node generates a greyscale map of concavities and shadow areas. Blend this into the colour design using a `Combine` node set to *Multiply* at a low strength (10–25%). Too much AO makes the map look muddy; a subtle amount significantly improves depth perception.

**Step 3: Export**
Mark the final colour node for export (`F3`). Set the file type to `.png` or `.tiff` (16-bit preferred for colour accuracy). Set the resolution to match your heightmap. Build.

**Step 4: Import into FAF editor**
In the FAF editor, add the exported image as a decal. Set the decal type to *Albedo*. Scale and position it to cover the entire playable area. Set the blend mode and opacity as appropriate — typically a low-to-moderate opacity so the tiled textures remain visible underneath.

---

## The Normal-Map Decal

### What It Does

The normal-map decal adds large-scale surface normals on top of those generated from the heightmap. In-game, the engine uses normals to compute how light interacts with the terrain surface. The heightmap-derived normals capture micro-scale surface detail at the map's rendered resolution — but macro-scale surface structure (large smooth rock faces, broad dune slopes) can benefit from supplemental normal data at a finer scale than the heightmap provides.

### Producing the Normal-Map Decal in Gaea

**Step 1: Connect to the `Normal Map` node**
Add a `Normal Map` node to your graph and connect it to the final terrain node (the same node you marked for export as your heightmap). The `Normal Map` node generates a tangent-space normal map from the terrain.

**Step 2: Adjust strength**
The `Normal Map` node has a *Strength* parameter. Higher values exaggerate surface normals; lower values produce a subtler result. For a map-wide decal intended to supplement rather than replace the engine's own normals, a moderate strength is appropriate.

**Step 3: Export**
Mark the `Normal Map` node for export. Set the file type to `.png` (16-bit). Resolution and other settings match the heightmap. Build.

**Step 4: Import into FAF editor**
Add the exported image as a decal. Set the decal type to *Normal Map*. Scale and position to cover the play area. Normal-map decals are typically blended at full or near-full strength.

---

## The Shadow Decal

### What It Does

The shadow decal is a greyscale image representing baked directional lighting — which areas of the terrain are lit and which are in shadow, from a fixed light direction. Placed as a decal, it adds a static but convincing sense of directional light that the engine's real-time lighting cannot fully replicate at the macro scale.

The shadow decal is the most optional of the three. For maps with complex terrain and prominent ridgelines, it can dramatically improve the sense of depth. For flatter maps, the benefit is smaller.

### Producing the Shadow Decal in Gaea

**Step 1: Add a `Light` node**
Connect a `Light` node to your terrain. The `Light` node simulates a directional light source hitting the terrain and outputs a greyscale image: white where the terrain is lit, dark where it is in shadow.

**Step 2: Set the light direction**
Choose a light direction consistent with FAF's in-game sun angle for the environment you are targeting. Mismatched light directions between the baked shadow and the engine's real-time sun produce a visually confusing result.

Key `Light` node parameters:

| Parameter | Description |
|---|---|
| Azimuth | Horizontal angle of the light source (compass direction) |
| Altitude | Vertical angle of the sun above the horizon |
| Intensity | Strength of the lit areas |
| Shadow Intensity | Strength of shadowed areas |

**Step 3: Soften if necessary**
A `Blur` node on the output of the `Light` node softens hard shadow edges. Real-world shadows from distant light sources are soft; sharp shadow edges from Gaea's `Light` node can look unrealistic at map scale.

**Step 4: Export**
Mark the `Light` node for export. Set the file type to `.png`. Resolution matches the heightmap. Build.

**Step 5: Import into FAF editor**
Add the exported image as a decal. Set the decal type to *Albedo* (shadow decals are treated as a darkening colour layer). Set the blend mode to *Multiply* and adjust opacity — typically 30–60% depending on the desired shadow strength.

---

## Stacking All Three Decals

In the FAF editor, the three decals are applied in the following logical order (bottom to top):

1. **Tiled stratum textures** (base)
2. **Albedo decal** — large-scale colour and AO
3. **Shadow decal** — Multiply blend to darken shadowed areas
4. **Normal-map decal** — contributes to lighting response

The combined result adds a coherent layer of depth, lighting, and colour that brings the map to a level of visual quality that tiled textures alone cannot achieve.

---

## Common Mistakes

### Decal does not align with terrain
This is almost always a resolution mismatch — the decal was rendered at a different resolution than the heightmap, causing a spatial offset. Ensure all assets are rendered from the same project at the same resolution.

### Ambient occlusion too aggressive
The `AO` node at full strength darkens valleys severely. Blend at low opacity (10–25% Multiply) and increase only if the result looks too flat.

### Shadow direction conflicts with in-game lighting
Choose the light direction of your `Light` node to match the in-game sun angle. The sun angle in FAF is set per-environment in the map script.

### Normal map shows tiling seams
This indicates the normal map was not exported seamlessly, or that the terrain was modified after the normal map was rendered. Always render the normal map last, from the same final terrain node used for the heightmap export.

---

## Remaining Questions

If you are stuck, ask in **#mapping-general** on the [FAF Discord](https://discord.gg/6F54xXrEkb). You can also contact IndexLibrorum (Prohibitorum) directly on Discord, or leave a message on the forum.
