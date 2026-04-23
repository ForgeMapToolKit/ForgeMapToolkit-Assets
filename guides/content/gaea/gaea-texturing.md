# Gaea Tutorial: Texturing in Gaea

This tutorial focuses on texturing your maps in Gaea. Using Gaea to texture your map is useful for three related purposes: quickly experimenting with different aesthetics, verifying that your masks are set up correctly, and creating the basis for a map-wide albedo decal.

This tutorial explains how to set up Gaea in a way that emulates how the FAF editor applies textures, and how to use this system to create a textured map.

Creating texture designs is, ultimately, a matter of taste. This tutorial focuses on the *concepts* behind making map designs rather than prescribing any particular aesthetic.

---

## Prerequisites

This tutorial assumes a basic understanding of image editing and FAF mapping. Familiarity with visual node-based programming and the Gaea basics is required. Refer to:

- [Official Gaea documentation](https://docs.quadspinner.com/Guide/index.html)
- [Producing terrain masks in Gaea](gaea-masks.md)

Texturing requires masks. Creating masks in Gaea is covered in the masks tutorial.

### Required Tools

- **Gaea** — the Indie version is free and sufficient for maps up to 20 km. [Download here.](https://quadspinner.com/download)
- **An image editor** — Photoshop, GIMP, or [Photopea](https://www.photopea.com/)
- **The FAF map editor**

> When specific nodes are referenced, they are highlighted like this: `Node`. Specific parameters are written like this: `Slope, 30, 90, 0`, meaning a `Slope` node with Min 30, Max 90, Falloff 0.

---

## Terminology

In this tutorial:

- **Texture** refers to the small tileable images used in the FAF editor to cover a stratum.
- **To texture** refers to the entire process of applying colour and texture to terrain.
- **Texture design** or **map design** refers to the colour output of Gaea's colour nodes. This can be used as the basis for a map-wide albedo decal.

---

## A Review of Texturing Approaches

### Tiled Textures (FAF Editor Approach)

FAF uses tiled textures: small images repeated across the map, exposed to specific terrain areas using masks. This gives high effective pixel density per area — especially at low zoom — but the textures are not specific to individual terrain features, only to the areas the mask exposes.

### Map-Wide Albedo Decal

A map-wide albedo decal is a single large image placed over the entire map. Unlike tiled textures, it can be very specific — every pixel can encode a different colour or detail. However, file size constraints mean the decal cannot approach the per-pixel resolution of tiled textures, especially on large maps.

### The Best of Both

The recommended approach is to combine both methods:

1. Design the full map texture in Gaea
2. Render a map-wide albedo decal from the design
3. Use that decal alongside tiled textures and stratum masks in the FAF editor

The decal adds large-scale colour variation and detail; the tiled textures add close-range surface quality. Since the masks need to be set up anyway, this workflow adds little extra effort.

---

## Colour Nodes

To texture your heightmap in Gaea, the following colour nodes are most important. These nodes are coloured **purple** in Gaea. The `Combine` node also turns purple when used to combine colour layers.

### QuickColor

`QuickColor` generates a gradient between two colours, applied to the heightmap based on elevation. The first colour is assigned to the highest areas, the second to the lowest. A *Bias* slider shifts the midpoint of the gradient. Increasing *Input Noise* makes the gradient irregular rather than smooth.

If both colour slots are set to the same colour, the node produces a flat single colour — useful for emulating a single FAF stratum texture.

### CLUTer and Synth

`CLUTer` is an advanced version of `QuickColor`: it allows multiple colour stops along the gradient, creating complex colour distributions. `Synth` works similarly but samples colours from an imported reference image. Both are well-suited for producing map-wide albedo textures.

### SatMap

`SatMap` is a powerful node that applies satellite-style colour maps derived from real-world terrain data. Gaea ships with a large library of presets — deserts, tundra, alpine, volcanic, and more. Connecting the heightmap to a `SatMap` node immediately produces a realistic-looking coloured terrain.

`SatMap` can be combined with other colour nodes by blending their outputs using the `Combine` node.

![satmap.png](/images/mapping/gaea/texturing/satmap.png)
> *Figure 1: Example of a SatMap applied to terrain. The colour distribution follows the terrain's elevation and slope data.*

---

## Emulating the FAF Editor in Gaea

The FAF editor applies textures by stacking stratum layers on top of each other, each exposed by its mask. This can be replicated in Gaea to preview what your textures and masks will look like in the editor.

The approach works as follows:

1. Start with a base colour (a `QuickColor` node representing stratum 0, the base layer)
2. For each additional stratum, create a `QuickColor` node representing that texture
3. Use the corresponding mask node as the **mask input** of a `Combine` node
4. Feed the previous result and the new `QuickColor` into the `Combine` node
5. Repeat for each stratum

![fafemulatorgraph.png](/images/mapping/gaea/texturing/fafemulatorgraph.png)
> *Figure 4: Emulating the FAF editor by sequentially stacking `Combine` nodes, with `QuickColor` nodes providing the texture colours and mask nodes providing the blend masks.*

With careful tweaking of masks and colours, this emulated result can closely match the actual in-editor appearance. Both the masks and the `QuickColor` outputs can then be exported and used directly in the FAF editor — the `QuickColor` exports serving as single-colour stand-ins for real textures.

Note that single-colour planes lack the surface detail of real tileable textures. This approach is best for layout validation and albedo decal generation, not as a final substitute for proper textures.

---

## Workflow: From Design to Map

1. **Define your masks** — see [Producing Terrain Masks](gaea-masks.md)
2. **Choose colour nodes** — `SatMap` for rapid results; `CLUTer` or stacked `QuickColor` nodes for precision control
3. **Build the FAF emulation graph** — stack `Combine` nodes with masks and colours
4. **Evaluate and iterate** — adjust mask parameters and colour choices until the design matches your intent
5. **Export the texture design** as a `.png` or `.tiff` for use as an albedo decal (see [Map-Wide Assets](gaea-mapwide-assets.md))
6. **Export the masks** — see the masks tutorial for the complete export workflow
7. **Import into FAF editor** — import masks, set up strata with real textures, layer the albedo decal on top

---

## Remaining Questions

If you are stuck, ask in **#mapping-general** on the [FAF Discord](https://discord.gg/6F54xXrEkb). You can also contact IndexLibrorum (Prohibitorum) directly on Discord, or leave a message on the forum.
