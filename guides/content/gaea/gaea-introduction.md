# Making High Quality Maps with Gaea — Tutorial Series Overview

Welcome to the Gaea Map-Making Tutorial Series for Forged Alliance Forever (FAF).

This series was written by **IndexLibrorum** (AKA Prohibitorum), who pioneered the use of Gaea in FAF mapping. An overview of his maps and original research can be found on the [FAF forum](https://forum.faforever.com/topic/6066/index-librorum-s-maps-assorted-projects-and-gaea-tutorials).

Gaea is a powerful, industry-standard terrain generation tool used in blockbuster VFX productions and AAA games — and, as it turns out, it is equally capable of producing excellent FAF maps. Whether you are a seasoned map maker or relatively new to terrain generation, this series provides the foundational knowledge and techniques to bring your map-making to the next level.

> **Software note:** This series uses [Gaea by Quadspinner](https://quadspinner.com/). As of June 2023, the Indie version is available for free and is sufficient for maps up to 20×20 km. Larger maps require an upgraded license.

---

## Project Files and Assets

Index has released Gaea project files and custom assets for his maps on GitHub. Custom decals, textures, and full project files are available at the [IndexLibrorumProhibitorum GitHub](https://github.com/IndexLibrorumProhibitorum). These assets are expected to become part of the official FAF project and will eventually be available through the map editor directly.

---

## Terminology

Some mapping concepts lack universally agreed-upon names. Refer to the [FAF Mapping Terminology page](/en/Development/Mapping/Terms) when in doubt. Note that Gaea-specific terms are defined within their respective tutorials, not on that page.

---

## Tutorial Series Structure

### 1. Basic Introduction to Mapping with Gaea
*→ [`gaea-basics.md`](gaea-basics.md)*

Covers the Gaea user interface, visual node-based programming, essential terrain generation tools, setting up scale and dimensions, and exporting heightmaps for the FAF map editor. Also covers procedural terrain features: mountains, craters, canyons, and more.

A beginner-friendly version is available: [`gaea-basics-beginner.md`](gaea-basics-beginner.md)

---

### 2. Producing Terrain Masks in Gaea
*→ [`gaea-masks.md`](gaea-masks.md)*

Explains how to create terrain masks using Gaea's procedural algorithms. Masks are required for defining texture distribution across the map. Covers mask requirements, the full export and import workflow, and common mistakes.

A beginner-friendly version is available: [`gaea-masks-beginner.md`](gaea-masks-beginner.md)

---

### 3. Texturing in Gaea
*→ [`gaea-texturing.md`](gaea-texturing.md)*

How to set up a texturing prototype in Gaea that emulates the FAF editor, how to evaluate and refine masks visually, and how to use SatMaps for realistic colour design. Also introduces the basics of creating custom tileable textures.

A beginner-friendly version is available: [`gaea-texturing-beginner.md`](gaea-texturing-beginner.md)

---

### 4. Creating Custom Textures
*→ [`gaea-custom-textures.md`](gaea-custom-textures.md)*

An advanced look at creating tileable, map-specific textures and their corresponding normal maps entirely within Gaea. Covers Voronoi-based terrain generation, seamless tiling, colour design, and export.

---

### 5. Creating Map-Wide Assets
*→ [`gaea-mapwide-assets.md`](gaea-mapwide-assets.md)*

Covers the three map-wide decals that add the finishing touches to any Gaea-made map: the **albedo decal** (map-wide colour/AO), the **normal-map decal** (large-scale surface normals), and the **shadow decal** (baked lighting). Explains the resolution mismatch problem and how to work around it.

---

### 6. Start to Finish: Project Workflow
*→ [`gaea-workflow.md`](gaea-workflow.md)*

A complete walkthrough of building a FAF map from scratch in Gaea — from first node to finished, importable assets. Ties together all previous tutorials into a single coherent pipeline.

---

## Help and FAQ

All tutorials include a section on common mistakes and fixes. If you are still stuck, the best place to ask is the **#mapping-general** channel on the [FAF Discord](https://discord.gg/6F54xXrEkb). You can also contact Prohibitorum directly on Discord.
