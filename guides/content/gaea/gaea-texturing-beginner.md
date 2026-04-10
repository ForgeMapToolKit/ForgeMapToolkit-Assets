# Texturing in Gaea — Beginner's Guide

This page explains the core idea behind texturing in Gaea before you work through the full tutorial.

---

## What does "texturing in Gaea" mean?

In the FAF editor, you texture a map by assigning images to stratum layers and using masks to control where each texture appears. Gaea can replicate this process visually — letting you preview what your map will look like *before* you import anything into the editor.

Beyond previewing, Gaea can also generate a **map-wide albedo decal**: a single large image that covers the whole map with custom colour and detail, used alongside the normal tiled textures.

---

## Why bother doing this in Gaea?

Two main reasons:

**1. Verify your masks**
Once you have masks, you want to know if they make sense visually. Are the cliff textures ending up on the cliffs? Is the valley texture too aggressive? By setting up a colour preview in Gaea, you see the answer immediately — without having to go back and forth to the FAF editor.

**2. Generate an albedo decal**
The colour output from Gaea's colour nodes can be exported as a large image and imported into the FAF editor as an albedo decal. This adds large-scale colour variation that tiled textures cannot provide on their own.

---

## Key concepts

### Colour nodes
Gaea has a set of purple nodes that work with colour rather than terrain shape. The most important ones are:

- **`QuickColor`** — maps two colours across the terrain by elevation. Simple and fast.
- **`CLUTer`** — maps many colours across the terrain with more control.
- **`SatMap`** — applies real-world satellite colour maps (desert, tundra, alpine, etc.) with one click. The fastest way to get a realistic-looking result.

### Stacking layers
To emulate the FAF editor, you stack colour layers using `Combine` nodes, feeding in a mask for each layer. The mask controls where each colour shows. The result looks like your map will look in the editor — approximately.

### It's an approximation
Gaea uses flat colours (one colour per stratum). The FAF editor uses tiled textures with surface detail. The in-Gaea preview will look smoother and more uniform than the final in-game result. Use it for layout decisions, not as a final quality check.

---

## What's next?

If you haven't set up your masks yet, start there:

→ **[Terrain Masks](gaea-masks.md)**

Then work through the full texturing tutorial:

→ **[Full texturing tutorial](gaea-texturing.md)**

If you want to go further with custom tileable textures created entirely in Gaea, see:

→ **[Creating Custom Textures](gaea-custom-textures.md)**

---

## Getting help

Ask in **#mapping-general** on the [FAF Discord](https://discord.gg/6F54xXrEkb).
