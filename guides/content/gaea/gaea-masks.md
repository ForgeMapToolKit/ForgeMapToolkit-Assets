# Gaea Tutorial: Producing Terrain Masks

The various map projects made possible by Quadspinner's Gaea all rely on a shared workflow for producing terrain masks. Gaea is an industry standard and a great tool to significantly speed up creating complex masks. Because of FAF's peculiarities and the fact that the game is more than a decade old, the process of producing masks is a bit involved. This tutorial explains the complete workflow.

---

## Prerequisites

This tutorial assumes a basic understanding of image editing and FAF mapping. It is also recommended that you familiarise yourself with the concept of *visual node-based programming*. A basic understanding of Gaea is required: while this tutorial explains the relevant nodes, broader software familiarisation is left to self-study. The [official Gaea documentation](https://docs.quadspinner.com/Guide/index.html) and a few YouTube tutorials on the basics are a good starting point.

### Required Tools

- **Gaea** — the Indie version is free and sufficient for maps up to 20 km. [Download here.](https://quadspinner.com/download)
- **An image editor** — Photoshop, GIMP, or the free online alternative [Photopea](https://www.photopea.com/)
- **The FAF map editor**

> Footnotes are marked as `[0]` where needed and collected at the bottom of the tutorial.

> When specific nodes are referenced, they are highlighted like this: `Node`. Specific parameters are written like this: `Slope, 30, 90, 0`, meaning a `Slope` node with Min 30, Max 90, Falloff 0.

---

## Terrain, Masks, and Stratum Layers

### A Quick Recap

Once terrain has been created, the next step is applying textures. Textures are applied to specific areas using masks. At most, **eight masks** can be used per map. Masks are greyscale images where the intensity of each pixel determines the opacity of the corresponding texture. These masks can be imported to and exported from the FAF editor.

Mask resolution is nearly the same as the heightmap, with one caveat: while heightmaps use resolutions of `2^n + 1`, masks use `2^n`. A 10 km map has a 513×513 px heightmap but **512×512 px** masks. Exporting at 513×513 px will cause import issues. `[1]`

### Strict Requirements for Masks

- Masks must be **8-bit, 1-channel, non-interleaved `.raw` files** at IBM-PC byte order (34-12). Any deviation — 16-bit depth, interleaved storage, wrong byte order — produces visible grid artefacts or import failure.
- The FAF engine **ignores greyscale values below 128**. Only values 128–255 drive albedo placement. A pixel at value 64 will show no texture at all, even though the mask is not black.
- Due to a shader bug, the **normal map** of a stratum is applied using the full 0–255 range, not the 128–255 threshold. A stratum's normal can therefore appear in areas where its albedo does not. `[2]`

![greyscaleexample.png](/images/mapping/gaea/masks/greyscaleexample.png)
> *Figure 1: Greyscale values below 128 (50% white) are ignored by the FAF engine when applying albedo. Values above 128 are used.*

---

## The Workflow Summarised

1. The terrain is created in or loaded into Gaea
2. Masks are defined using the relevant nodes
3. Masks are exported as `.png8` files
4. Greyscale values are adjusted in an image editor
5. Masks are saved as `.raw` files
6. Masks are imported into the FAF editor

For Project Dust, the exported masks (before greyscale adjustment) looked like this:

![projectdustmasks.png](/images/mapping/gaea/masks/projectdustmasks.png)
> *Figure 2: Overview of the exported masks for Project Dust. Each mask highlights different terrain features.*

After greyscale adjustment, the final mask (example: mask #5):

![dustmask5.png](/images/mapping/gaea/masks/dustmask5.png)
> *Figure 3: Greyscale-adjusted copy of mask 5.*

---

## Loading the Terrain in Gaea

To export terrain from the FAF editor: open your map, navigate to the **Terrain** tab, then the **Heightmap** subtab, and click *Export Heightmap*. This exports a 16-bit RGB, non-interleaved, IBM-PC `.raw` file.

Load this into Gaea using the **`File`** node. Due to differences in how Gaea and FAF interpret heightmaps, you may need to manually rescale the terrain vertically. The easiest way is via the **Raise** modifier: select the node, click the Raise button in the Properties panel, and increase the *Multiplier* value. For masking purposes this scaling is optional, but working at a scale similar to the FAF editor is generally easier.

![filenode.png](/images/mapping/gaea/masks/filenode.png)
> *Figure 4: A `File` node with the heightmap of Project Dust loaded. The Raise adjustment is selected, but the multiplier is set to 1.000 — no vertical scaling applied.*

---

## Defining Masks

The goal is to create distinct masks, each highlighting specific terrain features, so they can be used to control texture placement. The masks also allow you to prototype a set of colours and textures within Gaea before using them in the FAF editor.

![texturemockup.png](/images/mapping/gaea/masks/texturemockup.png)
> *Figure 5: A mockup of textures using the generated masks in Gaea.*

A good mask set should include at minimum:

- One mask per major terrain type
- A mask for cliffs and unpathable terrain
- A mask for dirt, dust, and soil
- A mask for highlights

Additional masks can add complexity to large homogenous sections.

Most masks are created using nodes from the **Data** section: `Height`, `Slope`, `Soil`, `Curvature`, `Flow`, and `Texture`. Their outputs are blended and combined using the `Combine` node.

### Example: Cliff Mask

To select all cliffs on Project Dust:

![cliffmask.png](/images/mapping/gaea/masks/cliffmask.png)
> *Figure 6: Node setup for the cliff mask.*

First, a `Slope` node is chained to the `File` node. The `Slope` node has three parameters:

- **Min** and **Max** — the angle range in degrees to select
- **Falloff** — the feathering of the selection edge. 0 = sharp cutoff; higher values = progressive blend.

![cliffmaskfalloff.png](/images/mapping/gaea/masks/cliffmaskfalloff.png)
> *Figure 7: The effect of increasing the Falloff value on the slope selection.*

Similarly, the `Height` node selects terrain at certain relative heights:

![bottomheight.png](/images/mapping/gaea/masks/bottomheight.png)
> *Figure 8: The bottom 50% of terrain selected, with the selection fading over the next 25%.*

### Combining Selections

Selections can be combined in multiple ways. To select only slopes in the **upper half** of the terrain, two approaches work equally well:

**Option A:** Select all slopes (`Slope, 30, 90, 0`), select the bottom 50% (`Height, 0, 50, 10, Normalized`), then subtract: `Combine, Subtract, 100%`.

**Option B:** Select the top 50% (`Height, 60, 100, 10, Normalized`) and chain it as a **mask input** into a `Slope, 30, 90, 0` node.

![partialselect.png](/images/mapping/gaea/masks/partialselect.png)
> *Figure 9: Two approaches to combining height and slope selections to isolate slopes in the top 50% of the terrain.*

Defining the full set of masks takes time and iteration. Rename nodes to reflect what they select. For Project Dust, the full node tree looked like this:

![dust-mask-nodes.png](/images/mapping/gaea/masks/dust-mask-nodes.png)
> *Figure 10: Overview of the node tree generating all masks for Project Dust. Complex at first glance, but built up one node at a time.*

> **Portals:** The small tags on some nodes are called *portals*. They allow connections between nodes on different worksheets. See the [Gaea documentation](https://docs.quadspinner.com/Guide/index.html) for an introduction.

---

## Exporting Masks

Select the relevant nodes and press `F3`, or right-click and choose *Mark for Export*. Marked nodes appear under the **Build** tab.

Adjust the build settings:

| Setting | Value |
|---|---|
| File type | `.png8` |
| Method | Normal Build |
| Resolution | Mask resolution for your map size (512 for 10 km, etc.) `[1]` |
| Colorspace | sRGB |
| Range | `Raw` (or `Remapped, 0.5, 1` to skip greyscale adjustment step) `[3]` |
| Baked Cache | Use |

Choose an output folder and press *Start Build*.

---

## Adjusting Masks

If exported with *Range: Raw*, the greyscale values must be adjusted so that only values 128 and above are used — because the FAF engine discards everything below 128. Masks exported with *Remapped, 0.5, 1* already handle this and can skip this step.

Adjustment: open the mask in your image editor and use **Levels**. Set the **output black point to 128**. This remaps the range so that what was 0% becomes 128 and what was 100% stays 255 — placing the entire mask content in the 128–255 range the engine uses.

---

## Saving as .raw

To save as `.raw` in Photoshop, Photopea, or GIMP, the following settings are required:

- **Bit depth:** 8-bit
- **Channels:** 1 (greyscale — flatten or desaturate if the file is RGB)
- **Interleaving:** non-interleaved
- **Byte order:** IBM-PC (also listed as 34-12 in some software)
- **Resolution:** must exactly match the required mask size for your map

Saving as 16-bit or interleaved are the two most common mistakes and both produce the grid artefact pattern shown in the troubleshooting section below.

---

## Importing Masks

Navigate to the **Textures** tab in the FAF editor, select a stratum, go to the **Settings** subtab, and click *Import Selected Stratum Mask*. The texture for that stratum will now appear where the mask exposes it.

---

## Common Mistakes

### Visible lines or grid artefacts in masks

![masksbug.png](/images/mapping/gaea/masks/masksbug.png)

If you see a pattern like the above, the `.raw` file was saved incorrectly. The two most common causes:

- Saved as **interleaved** instead of non-interleaved
- Saved as **16-bit** instead of 8-bit

Check both settings in your image editor's raw export dialog. If you are unsure which setting caused the issue, re-export from Gaea as `.png8`, verify it looks correct in an image editor, then re-save as `.raw` with all settings explicitly confirmed.

### Wrong mask resolution

The mask resolution is **not** the same as the heightmap resolution. A 10 km map needs 512×512 px masks, not 513×513 px. This is the most common import problem. Debug by exporting a mask directly from the FAF editor, checking its dimensions in an image editor, and matching that resolution in Gaea's build settings.

---

## Remaining Questions

If you are stuck, ask in **#mapping-general** on the [FAF Discord](https://discord.gg/6F54xXrEkb). You can also contact IndexLibrorum (Prohibitorum) directly on Discord, or leave a message on the forum.

---

## Footnotes

**[1]:** The GPG editor is known to interfere with these values. Any map that has ever been opened in the GPG editor is suspect. Always verify the required mask resolution by exporting a mask from the FAF editor and checking it in an image editor.

**[2]:** There is a semi-functional workaround to prevent normal maps from showing where they shouldn't. Finding it has been left as an exercise to the reader.

**[3]:** If you plan to edit masks further in Photoshop (e.g. for the workaround in `[2]`), export with *Raw* range. The quickest method is *Remapped*, but *Raw* gives more flexibility.
