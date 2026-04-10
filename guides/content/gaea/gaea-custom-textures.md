# Gaea Tutorial: Creating Custom Textures

The previous texturing tutorials focused on the large-scale work of colouring and texturing the map as a whole. This tutorial covers a more targeted application: using Gaea to create the **tileable textures** themselves — the small repeating images you assign to stratum layers in the FAF editor.

Creating textures in Gaea allows you to tailor them precisely to your map, without navigating licensing issues or relying on stock assets.

---

## Prerequisites

This tutorial assumes familiarity with Gaea and the earlier tutorials in this series. In particular:

- [Gaea Basics](gaea-basics.md) — node types, graph structure, export workflow
- [Texturing in Gaea](gaea-texturing.md) — colour nodes and the SatMap/CLUTer workflow

---

## Requirements for Tileable Textures

For a texture to work well in the FAF editor it must meet two requirements:

1. **Tileable** — repeating the texture produces no visible seams
2. **Accompanied by a normal map** — Gaea can generate this directly

For resolution: **512 px** textures generally suffice. **1k** textures are possible at no extra effort in Gaea, since the export resolution is set at build time, not during design.

Note that texture file sizes increase significantly at higher resolutions. 512 px is a practical default.

---

## Making a Texture Tileable

The `Seamless` node adjusts the edges of any texture to ensure it tiles without visible seams. However, there are some subtleties to its correct use.

### For Greyscale (Terrain) Data

Connecting a terrain node → `Seamless` node works directly. This produces a tileable heightmap, from which a normal map can be generated using the `Normal Map` node.

### For Colour Data

Colour nodes in Gaea produce 3-channel outputs (RGB). The `Seamless` node does not accept 3-channel colour on its *primary* input — but it **does** accept colour data on its *secondary* input.

The correct approach:

1. Finalise the colour output in a colour or `Combine` node
2. Connect the underlying **greyscale terrain** to the **primary input** of `Seamless`
3. Connect the **colour output** to the **secondary input** of `Seamless`

When rendered, this produces two export files: one for the greyscale terrain (used for the normal map) and one for the colour layer — both seamlessly tileable. The secondary input exists specifically for this purpose.

> **Note:** The older workaround using `RGBSplit` / `RGBMix` nodes to manually split and rejoin the colour channels is no longer needed. The secondary input of `Seamless` handles colour data directly as of Gaea's current versions.

### Adding Baked Lighting

Because `Seamless` applied to colour data outputs a flat colour without terrain shadows, the result can look artificially even. To bake lighting into the texture, connect the terrain output to a `Light` node and composite the result onto the colour layer before export.

---

## Generating a Normal Map

Connect the seamless terrain output (greyscale) to a `Normal Map` node. This produces a standard tangent-space normal map compatible with the FAF editor.

Ensure that the `Seamless` node used for the terrain sits *before* the `Normal Map` node in the chain — not after. A non-seamless normal map will produce visible seams in-game even if the albedo texture does not.

---

## Example: Ice Texture for Project Albus

For Project Albus, the goal was an ice texture with natural cracks, colour variation, and traces of snow or scuffed ice.

![projectalbusice_comp.png](/images/mapping/gaea/texturing/projectalbusice_comp.png)
> *Figure 5: Custom ice texture created for Project Albus. Left: colour output. Right: corresponding normal map.*

### Base Terrain

Two `Voronoi` nodes were used at different scales:

- **Main node:** `Voronoi [Voronoi: Scale 82, Jitter 45, Seed 102163], [Warp: Complex, Freq 10, Amp 17, Oct 12], [Advanced: ScaleX 1.0, ScaleY 1.0, Funct Euclidian, Form D], [Clamp: 0, 2]`
- **Secondary node** (adjustments from main only): `Warp Amp 14, ScaleX 2.0, ScaleY 2.0`

The key setting is the `Form D` mode under Advanced Settings. The `Form` parameter selects the distance function the Voronoi algorithm uses — each mode produces a structurally different pattern. `Form D` produces elongated, crack-like forms appropriate for ice or fractured rock. Other modes (`A`, `B`, `C`) tend toward rounder cell boundaries. Changing `Form` is more significant than adjusting `Scale` or `Jitter` — try each mode before fine-tuning other parameters.

The two nodes were blended using `Combine, Add, 14%`. The low blend strength adds secondary detail without overwhelming the main crack structure.

### Normal Map

The output of the combined Voronoi nodes feeds directly into a `Normal Map` node, producing a matching normal map.

### Colour Design

Several `Data` nodes (`Texture`, `Soil`, `SurfTex`) were used as inputs to `QuickColor` and `SatMap` nodes to produce colour variation based on surface characteristics rather than elevation alone. Multiple stages of `QuickColor` nodes with slightly different inputs and colour settings were blended together for more complex variation. White highlights were added using `SurfTex` outputs.

Broad colour corrections were applied at the end using the `ColorFX` node: brightness, contrast, HSL, and autolevels. Lighter and darker variants of the texture were produced by duplicating the graph and adjusting the final `ColorFX` node.

### Final Graph

![projectalbusicegraph.png](/images/mapping/gaea/texturing/projectalbusicegraph.png)
> *Figure 6: The complete node graph for the ice texture. The two `Seamless` nodes connected directly to the `Voronoi` nodes are bypassed — they were kept in the graph to illustrate the older workaround, but are not active in the final setup.*

---

## General Workflow

1. **Design the base terrain** using noise or pattern nodes (`Voronoi`, `Perlin`, `Ridgemap`, etc.)
2. **Generate the normal map** from the greyscale terrain
3. **Design the colour** using `QuickColor`, `CLUTer`, or `SatMap` with `Data` node inputs for variation
4. **Apply seamless tiling** using the `Seamless` node with colour on the secondary input
5. **Bake lighting** if desired using a `Light` node
6. **Apply final colour corrections** with `ColorFX`
7. **Export** at the desired resolution (512px or 1k recommended)

---

## Remaining Questions

If you are stuck, ask in **#mapping-general** on the [FAF Discord](https://discord.gg/6F54xXrEkb). You can also contact IndexLibrorum (Prohibitorum) directly on Discord, or leave a message on the forum.
