# Gaea Tutorial: A Basic Introduction to Mapping with Gaea

The various map projects made possible by Quadspinner's Gaea demonstrate how powerful a terrain design application can be for FAF mapping. Gaea is an industry standard that significantly speeds up the creation of heightmaps, masks, and decals. Because of FAF's peculiarities and the fact that the game is more than a decade old, the process of producing these assets is a bit involved. This tutorial discusses the basics of Gaea and how it can be used to create the main heightmap for your terrain.

![luminarybreakdown](blob:file:///b03c08cd-1c24-4da9-9f98-005a6399f815)
> *Figure 1: A breakdown of the map Project Luminary, showing all the assets generated in Gaea. Some stratum textures are stock FAF textures and are included here to illustrate the different components of the map.*

---

## Prerequisites

This tutorial assumes a basic understanding of image editing and FAF mapping. It is also recommended that you familiarise yourself with the concept of *visual node-based programming*. [This 6-minute video](https://www.youtube.com/watch?v=1A1xXfTlKqM) is a good starting point, as is the [official Gaea documentation](https://docs.quadspinner.com/Guide/index.html).

### Required Tools

- **Gaea** — the Indie version is free and sufficient for maps up to 20 km. [Download here.](https://quadspinner.com/download)
- **An image editor** — Photoshop, GIMP, or the free online alternative [Photopea](https://www.photopea.com/)
- **The FAF map editor**

> Footnotes are marked as `[0]` where needed and collected at the bottom of the tutorial.

> When specific nodes are referenced, they are highlighted like this: `Node`. Specific parameters are written like this: `Slope, 30, 90, 0`, meaning a `Slope` node with Min 30, Max 90, Falloff 0.

---

## Introducing Gaea

Gaea is a graph-based application for creating terrain, focused on simulating realistic erosion. Different nodes are linked to one another to create complex shapes and structures. While working in Gaea, you will navigate between several panels.

### The Workspace

A typical workspace in Gaea consists of:

- **Viewport** — shows the terrain or mask in 3D. Can be rotated, scaled, and panned. Press the `2D` button in the viewport toolbar for a top-down view.
- **Graph surface** — where nodes and their connections are displayed. Clicking a node shows its contents in the viewport.
- **Properties panel** — appears when you click a node; lets you adjust its parameters.
- **Main toolbar** — contains the save button, viewport resolution selector, and build controls.
- **Toolbox** — contains all available nodes, grouped and colour-coded by type.

![workspace](blob:file:///de1f88de-e54f-4a42-980b-345130469b00)
> *Figure 2: Typical Gaea workspace. Red: Main toolbar. Orange: Toolbox. Yellow: Viewport and viewport toolbar. Green: Graph surface. Blue: Properties panel.*

> **Tip:** Lock the viewport to a specific node by selecting it and pressing `F`. A green circle appears on the node to indicate it is locked. This is very useful when adjusting parameters early in the chain while watching the result further downstream. Press `F` again to unlock.

The **resolution selector** in the main toolbar is important: Gaea recalculates the terrain every time you switch resolution. Resolution can drastically affect the shape of the terrain — elements may shift or change form. It is generally recommended to work at the resolution you intend to export.

The **save button** has a small `(+)` button next to it. Clicking it creates a versioned copy of your project (e.g. `Project Luminary V1` → `V1001` → `V1002`). Use this frequently. Gaea's undo/redo has historically been unreliable, and versioned saves are your safety net. The save files are very small — do not hesitate to create new versions.

---

### Nodes and Graphs

Nodes are colour-coded by type:

| Colour | Type | Examples |
|---|---|---|
| Green | Terrain primitives | `Mountain`, `Dunes`, `Canyon`, `Crater`, `Plates` |
| Light blue / Teal | Transform and adjustment nodes | `Combine`, `Transform`, `Warp`, `Blur` |
| Light/dark orange | Erosion nodes | `Erosion`, `Wizard`, `Thermal` |
| Darker orange | Data nodes — select terrain features | `Slope`, `Height`, `Curvature`, `Soil`, `Flow` |
| Purple | Colour nodes | `QuickColor`, `SatMap`, `CLUTer`, `ColorFX` |

The `Combine` node changes from teal to purple when used to blend colour layers.

Nodes have one or more **inputs** and **outputs**. Hovering over a port shows its name and whether a connection is required. Required ports match the node's colour; optional ports are grey. Many nodes also have a dedicated **mask input**, always shown in purple, which restricts the node's effect to the area defined by the connected mask node.

Node states:

- **Red dotted border** — improperly connected or errored
- **Blue dotted border** — not yet rendered; click to calculate
- **Solid border** — rendered successfully
- **Blue glow** — currently selected

![nodes](blob:file:///7f1dfc08-6abe-482a-babe-e6aa7824e8d3)
> *Figure 4: Left to right: a properly connected selected node, an unrendered node, and a node that produced an error. Note the three inputs (one of which is a mask port) and one output on the first node.*

> **Tip:** If Gaea gets stuck in an error it cannot resolve, select the whole graph and press the *Force a Refresh* button at the bottom right of the graph surface. If that fails, double-check connections — a common mistake is connecting to a secondary rather than a primary input. If all else fails, restart Gaea.

---

### Node Parameters

Each node has a set of parameters visible in the Properties panel when the node is selected. Most parameters include a small randomisation button (`?`) that generates a random value, useful for quickly exploring variations.

At the bottom right of the Properties panel are **modifier buttons** — small icons that open additional adjustment layers stacked onto the node. Common modifiers include `Clamp`, `Raise`, and `Warp`. These modifiers behave like hidden nodes inserted between the current node and whatever it feeds into.

#### Using Greyscale Values to Select

All node outputs are essentially greyscale images. Greyscale values can serve as selections: white areas receive the full effect of a downstream node; black areas receive none. Values in between correspond to a proportional effect.

This principle underlies the mask system: feeding a node's output into the mask port of another node restricts that node's effect to the white regions of the mask.

![masks2_copy](blob:file:///d599175f-ea60-4b78-9f1c-e9df9f5359bf)
> *Figure 12: Erosion applied to only half a mountain using a mask. Panel 2 and 3 show the same node in different display modes. The `Fold` node was used to slightly alter the `Mountain` result and does not affect the masking principle.*

---

## Generating Terrain

### Primitive Nodes

The starting point for most terrains is one or more **primitive nodes** — nodes that generate a base terrain shape from scratch. Common examples include `Mountain`, `Dunes`, `Canyon`, `Crater`, `Badlands`, and `Plates`. Each accepts a variety of parameters and a seed value for randomisation.

Primitives are generally combined and modified using adjustment nodes such as `Combine`, `Transform`, `Warp`, and `Blur`, and then subjected to erosion.

### Erosion

Erosion nodes are the most powerful tools in Gaea for producing realistic terrain. The two most commonly used are:

- **`Erosion`** — a full hydraulic and thermal erosion simulation. Produces realistic riverbeds, sediment deposits, and cliff faces.
- **`Wizard`** — a simplified erosion node that is easier to control and suitable for most FAF mapping purposes.

Erosion is computationally expensive. Working at a lower resolution during design and switching to a higher resolution only for final export is a practical approach.

### Creating Symmetry

FAF competitive maps require symmetry. Gaea does not produce symmetric terrain by default, but this can be achieved using the `Flip` and `Combine` nodes.

The `Flip` node supports three modes: *Horizontal*, *Vertical*, and *Both*. Combining the flipped copy with the original yields a symmetric heightmap.

![mirroring](blob:file:///e87e1a90-5a14-4c55-b6e2-676ad95b77b3)
> *Figure 13: Three types of symmetry using the `Flip` node. `Combine, Add, 100%` was used in each case.*

For more complex symmetry (rotational, point, diagonal), multiple `Flip` and `Combine` nodes can be chained accordingly.

---

## Rendering Your Heightmap

When your terrain is complete, mark the final node for export by selecting it and pressing `F3`, or by right-clicking and choosing *Mark for Export*. The marked node will appear under the **Build** tab in the top right.

Adjust the build settings as follows:

| Setting | Value |
|---|---|
| File type | `.raw` |
| Method | Normal Build |
| Resolution | Match your map's heightmap exactly: 257 px (5 km), 513 px (10 km), 1025 px (20 km) |
| Colorspace | sRGB |
| Range | Raw |
| Baked Cache | Use |

> **Fallback:** If Gaea refuses to render a specific node, add a `Transform` node after it and mark the `Transform` node for export instead. Some terminal nodes are known to fail as export targets; `Transform` reliably produces output.

### Rescaling Height

If the vertical scale is wrong after importing into the FAF editor, several options are available:

- **`Clamp` node** — scale the heightmap proportionally before export
- **Raise modifier** — available in the modifier panel of any node; behaves similarly to `Clamp`
- **Remapped range** — set the *Range* option in the Build menu to *Remapped* and adjust the maximum value

Some trial and error is expected.

---

## Common Errors and Checklist

**Heightmap not importing correctly into FAF editor:**
- Verify you are using the correct resolution
- Verify the file is exported as `.raw`
- Try setting *Baked Cache* to *None* and re-rendering

**Gaea producing node errors:**
- Verify all connections are correct — the most common mistake is connecting to a secondary input instead of a primary one
- Force-refresh the graph (button at bottom right of graph surface)
- Replace the bugged node
- Restart Gaea

**Gaea refusing to render:**
- Add a `Transform` node at the end of the chain and mark that for export instead. Some nodes are known to fail as export targets; `Transform` is reliable.

---

## Remaining Questions

If you are stuck, ask in the **#mapping-general** channel on the [FAF Discord](https://discord.gg/6F54xXrEkb). You can also contact IndexLibrorum (Prohibitorum) directly on Discord, or leave a message on the forum.
