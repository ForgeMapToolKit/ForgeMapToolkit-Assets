# Terrain Masks — Beginner's Guide

This page explains what terrain masks are and why you need them, before you work through the full technical tutorial.

---

## What is a mask?

A mask is a greyscale image. In FAF, masks tell the engine **where to show each texture**. White pixels = show texture here, black pixels = don't show it. Values in between = partially show it.

You can have up to **eight masks** per map, one per stratum layer.

Without masks, textures cover the entire map uniformly. With masks, you can put rocky textures on cliffs, sandy textures in low areas, and so on — automatically, based on the actual shape of your terrain.

---

## Why generate masks in Gaea instead of painting them by hand?

You can hand-paint masks in the FAF editor. For small maps or simple layouts this is fine. But:

- Hand-painted masks become tedious on large maps
- They don't automatically respond to terrain shape
- Getting smooth gradients on cliffs and slopes is difficult by hand

Gaea generates masks **procedurally** — using algorithms that look at the terrain shape and automatically identify slopes, heights, valleys, ridges, and more. The result is masks that perfectly follow the terrain with far less manual work.

---

## Key concepts

### The greyscale rule

FAF only uses greyscale values **128–255** when placing albedo textures. Anything below 128 is ignored entirely — a pixel at value 64 shows no texture, even though it looks grey. This means your mask output from Gaea (which uses the full 0–255 range) must be remapped before import. The full tutorial explains exactly how to do this.

### File format

Masks must be saved as **8-bit, 1-channel, non-interleaved `.raw` files** at IBM-PC byte order. These are exact requirements — 16-bit depth or interleaved storage produces a distinctive grid artefact pattern when imported. Your image editor handles the conversion; the full tutorial walks through exactly which settings to use.

### Mask resolution

Mask resolution is slightly different from heightmap resolution. A 10 km map uses a 513×513 px heightmap but **512×512 px** masks. Getting this wrong is the most common source of import problems.

---

## What does the workflow look like?

In short:

1. Load your heightmap into Gaea
2. Use data nodes (`Slope`, `Height`, etc.) to select terrain features
3. Export the selections as `.png8` files
4. Remap the greyscale values in an image editor
5. Save as `.raw`
6. Import into the FAF editor

It takes some practice, but once set up it is much faster than hand-painting — and produces far more detailed, terrain-aware results.

---

## What's next?

Once you understand what masks are and why they work this way, work through the full tutorial:

→ **[Full masks tutorial](gaea-masks.md)**

If you haven't yet read the basics tutorial, it may help to start there first:

→ **[Gaea Basics](gaea-basics.md)**

---

## Getting help

Ask in **#mapping-general** on the [FAF Discord](https://discord.gg/6F54xXrEkb).
