# Gaea Tutorial: Map-Making Workflow — Start to Finish

This tutorial ties together the entire Gaea pipeline into a single coherent workflow. Rather than introducing new concepts, it walks through the process of building a complete FAF map — from the first node to a fully importable set of assets — referencing the relevant tutorials at each stage.

Use this page as a **checklist and reference** when making a map.

---

## Prerequisites

This tutorial assumes you have read — or are willing to refer back to — all previous tutorials in this series:

- [Gaea Basics](gaea-basics.md)
- [Producing Terrain Masks](gaea-masks.md)
- [Texturing in Gaea](gaea-texturing.md)
- [Creating Custom Textures](gaea-custom-textures.md) *(optional)*
- [Creating Map-Wide Assets](gaea-mapwide-assets.md)

If you are new to any part of this, work through those tutorials first. This workflow page will still be here.

---

## Before You Open Gaea

### 1. Define your map concept

Before touching Gaea, decide:

- **Map size** — 5 km, 10 km, 20 km? This determines heightmap and mask resolution.
- **Number of players and symmetry type** — 2-way, 4-way, rotational? Symmetry setup in Gaea depends on this.
- **Terrain character** — mountainous? Canyon? Open plains with elevated ridges? Flat with cliff features? Having a rough concept prevents endless iteration.
- **Approximate number of strata** — how many distinct terrain types (grass, rock, cliff, sand, snow…)? Each needs a mask. Up to 8 masks are available.

### 2. Set up the FAF editor first

Create the map in the FAF editor before working in Gaea:

1. Create a new map at the intended size
2. Export the default flat heightmap from the FAF editor (Terrain tab → Heightmap subtab → Export Heightmap). This gives you a correctly sized `.raw` file to load into Gaea if you want to start from the editor's baseline.
3. Note the required heightmap resolution for your map size:

| Map size | Heightmap resolution | Mask resolution |
|---|---|---|
| 5 km | 257 × 257 px | 256 × 256 px |
| 10 km | 513 × 513 px | 512 × 512 px |
| 20 km | 1025 × 1025 px | 1024 × 1024 px |

---

## Phase 1 — Terrain Generation

*Reference: [Gaea Basics](gaea-basics.md)*

### Step 1: Start a new Gaea project

Open Gaea and create a new project. Set the viewport resolution to your target heightmap resolution. Name your project and set up versioned saves from the start — click `(+)` next to Save every time you make a significant change.

### Step 2: Build the base terrain

Choose one or more primitive nodes to establish the base terrain shape. Common starting points:

- `Mountain` — for elevated central masses
- `Canyon` — for deep cuts and ravine systems
- `Dunes` — for rolling, open terrain
- `Crater` — for impact features
- `Plates` — for tectonic-style uplift with flat mesas

Combine primitives using `Combine` (Add, Max, or Screen modes) to build more complex shapes. At this stage, keep it rough — erosion will add the detail.

### Step 3: Apply erosion

Connect one or more erosion nodes to refine the terrain. For most FAF purposes, `Wizard` provides the right balance of control and realism. `Erosion` offers more realism and more parameters to control.

Erosion is computationally expensive. Work at a lower viewport resolution (0.5k) during design and switch to the export resolution only when finalising.

### Step 4: Establish symmetry

Apply the `Flip` node to mirror the terrain. Connect the original and the flipped copy into a `Combine` node set to *Add, 100%*. The correct `Flip` mode depends on your symmetry type:

| Symmetry | Flip mode |
|---|---|
| Left–right | Horizontal |
| Top–bottom | Vertical |
| Both axes | Both |
| Rotational (180°) | Both + additional Combine |

For rotational symmetry with more than 2-fold, additional `Flip`/`Combine` combinations or use of the `Transform` node (for rotation) are required.

### Step 5: Polish and scale

Add any final adjustments: `Clamp` to control the height range, `Warp` for minor surface variation, `Blur` to smooth sharp transitions. Use the `Raise` modifier on the last node to fine-tune vertical scale for the FAF editor.

### Step 6: Export the heightmap

Mark the final terrain node for export (`F3`). Set file type to `.raw`, resolution to the heightmap resolution for your map size, Colorspace to sRGB, Range to Raw. Build. Import into the FAF editor to verify the terrain looks as expected.

---

## Phase 2 — Terrain Masks

*Reference: [Producing Terrain Masks](gaea-masks.md)*

### Step 7: Plan your mask set

With the terrain finalised, decide what your mask set needs to include. A typical set:

- **Base** — covers most of the terrain, the lowest-priority stratum
- **Cliff / steep slope** — selects all steep or impassable terrain
- **High elevation** — selects peaks and ridgelines
- **Low / valley** — selects flat low areas, riverbeds, crater floors
- **Dirt / transition** — selects intermediate zones between terrain types
- **Highlight / accent** — a broad soft mask for adding a secondary colour pass to large areas

Up to 8 masks total.

### Step 8: Build the mask nodes

Using the same terrain node as the input (do not modify the terrain — add mask nodes *alongside* the existing graph, not after it), define each mask using `Data` section nodes:

- `Slope` — for cliff and gradient selection
- `Height` — for elevation-based selection
- `Curvature` — for convex/concave surface selection
- `Soil` — for sediment and deposit area selection
- `Flow` — for drainage paths and riverbeds

Combine and subtract masks using the `Combine` node. Name each node to reflect what it selects.

### Step 9: Export masks

Mark all mask nodes for export. Set file type to `.png8`, Range to `Remapped, 0.5, 1` (to avoid a separate greyscale adjustment step). Resolution must match the **mask** resolution for your map size (not the heightmap resolution). Build.

### Step 10: Convert and import masks

If you used *Raw* range: adjust levels in an image editor to remap values to the 128–255 range. Save each mask as 8-bit, non-interleaved, 1-channel `.raw`. Import each mask into the FAF editor on its corresponding stratum layer.

---

## Phase 3 — Texture Design and Verification

*Reference: [Texturing in Gaea](gaea-texturing.md)*

### Step 11: Build the texture design

Using the masks from Phase 2 as blend controls, build the FAF editor emulation graph:

1. Start with a `QuickColor` or `SatMap` node as the base stratum colour
2. For each additional stratum, add a `QuickColor` node and connect the corresponding mask as the mask input of a `Combine` node
3. Evaluate the result in the viewport. Adjust mask parameters and colour choices iteratively.

This is primarily a verification step — if the texture design looks wrong in Gaea, adjust the masks before importing them into the FAF editor.

### Step 12: Iterate

Common adjustments at this stage:

- Cliff mask covers too much / too little → adjust `Slope` node Min/Max
- Valley mask bleeds into slopes → add a `Combine, Subtract` with the cliff mask
- Large areas of one terrain type look homogenous → add a secondary mask with a `Soil` or `Curvature` node to break up the area

Repeat until satisfied with the visual layout.

---

## Phase 4 — Map-Wide Assets

*Reference: [Creating Map-Wide Assets](gaea-mapwide-assets.md)*

### Step 13: Produce the albedo decal

From the finalised texture design:

1. Add an `AO` node connected to the terrain. Blend it into the colour output using `Combine, Multiply, 15–25%`
2. Mark the final colour node for export. File type `.png` (16-bit), resolution matching the heightmap. Build.
3. Import into the FAF editor as an Albedo decal covering the full play area.

### Step 14: Produce the normal-map decal

1. Add a `Normal Map` node connected to the final terrain node
2. Mark for export. File type `.png` (16-bit). Same resolution. Build.
3. Import into the FAF editor as a Normal Map decal.

### Step 15: Produce the shadow decal (optional)

1. Add a `Light` node connected to the terrain. Set Azimuth and Altitude to match the in-game sun direction for your target environment.
2. Optionally, add a `Blur` node after `Light` to soften shadow edges.
3. Mark for export. File type `.png`. Same resolution. Build.
4. Import into the FAF editor as an Albedo decal with Multiply blend mode, opacity 30–60%.

---

## Phase 5 — Final Assembly in the FAF Editor

### Step 16: Set up stratum layers

For each stratum:

1. Assign a tileable texture (stock FAF textures, or custom textures from [Creating Custom Textures](gaea-custom-textures.md))
2. Verify the imported mask exposes the texture correctly
3. Adjust stratum scale and texture settings as needed

### Step 17: Layer the decals

Apply the decals in order:

1. Albedo decal — normal blend, moderate opacity
2. Shadow decal — Multiply blend, moderate opacity
3. Normal-map decal — full strength

Evaluate the combined result and adjust decal opacities.

### Step 18: Final checks

- [ ] Symmetry is correct (check in top-down view)
- [ ] All passable terrain is passable (check with pathfinding overlay)
- [ ] Heightmap scale is appropriate (no cliffs too steep to path around)
- [ ] All 8 strata (or however many you use) display correctly
- [ ] Decals align with terrain with no spatial offset
- [ ] Map exports without errors from the FAF editor

---

## Iterating After the First Import

It is normal to find issues after importing everything into the FAF editor. Common second-pass fixes:

- **Terrain needs adjustment** → go back to Gaea, adjust nodes, re-export heightmap. Re-import and re-check.
- **Mask misses a feature** → go back to Gaea, adjust the relevant mask node parameters, re-export that mask. Re-import.
- **Decal looks misaligned** → verify that the decal and heightmap were exported at the same resolution from the same project state.
- **Texture design looks different in editor** → this is normal. The in-editor result uses tiled textures, not flat colours. Use the albedo decal to compensate for large-scale colour differences.

---

## Summary Checklist

| Phase | Steps | Output |
|---|---|---|
| Terrain | 1–6 | `.raw` heightmap |
| Masks | 7–10 | Up to 8 `.raw` mask files |
| Texture Design | 11–12 | Verified mask layout, no new files |
| Map-Wide Assets | 13–15 | Albedo, normal map, shadow `.png` decals |
| FAF Assembly | 16–18 | Complete, playable map |

---

## Remaining Questions

If you are stuck, ask in **#mapping-general** on the [FAF Discord](https://discord.gg/6F54xXrEkb). You can also contact IndexLibrorum (Prohibitorum) directly on Discord, or leave a message on the forum.
