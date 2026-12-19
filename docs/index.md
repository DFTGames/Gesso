---
title: Home
nav_order: 1
---

# Gesso manual

Gesso is an Unreal Engine editor plugin for painting layered PBR textures directly on meshes in the level viewport. You paint, fill and stack layers on a mesh where it stands in your level, and Gesso exports ordinary textures and a material instance into your project. Nothing at runtime depends on the plugin.

## Who it is for

Gesso is for texture artists and level artists who want to texture a mesh inside Unreal Engine, without a round trip to an external painting tool. If you know standalone layer-based texturing tools, many ideas will feel familiar: layers with masks, fill layers, smart masks driven by baked maps, alphas and grunges.

## Status

Gesso 1.1.0 is the current release, for **Unreal Engine 5.9 and 5.8 on Windows 64-bit**. Please [report anything that goes wrong](known-limits.html#reporting-a-bug).

### Version history

- **1.1.0** (December 2026): texture bombing on [material layers](layers.html#material-layers); a material layer's own sliders update the viewport while you drag; its material's parameters in a collapsible section after Gesso's settings; the Add Material Layer and Missing Source Materials dialogs no longer block the editor; a "Please wait" window while the mode or a project starts; fixes for the colour picker's eyedropper, undo with the brush's colour picker open, and values typed into a material parameter.
- **1.0.1** (December 2026): the first release on Fab, for Unreal Engine 5.9 and 5.8.

Gesso is made for Unreal Engine today. Versions for Unity and Godot are planned: see the [roadmap](https://github.com/orgs/DFTGames/projects/3/views/2).

## What Gesso does

- Paint, fill, material and text layers, each with its own mask, blend modes and opacity, over seven channels: Base Colour, Normal, Roughness, Metallic, Height, Ambient Occlusion and Emissive.
- A brush with alphas from a built-in library (hard surface height stamps included), any texture as an alpha or a stamp, straight lines with Shift (dragged, or joined to the last stroke with a click) or at a fixed angle, and an exact preview of the next dab (one stamp of the brush) before you click.
- Fill layers with texture tiling, texture bombing to hide repeats, Planar and Cylindrical projection, and Shapes from a library of tiling grunges and patterns.
- Material layers that bring an existing Unreal material into the project, with tiling and texture bombing too.
- Text placed on the mesh by clicking, flat or wrapped round a curved surface, and editable afterwards.
- Baked Ambient Occlusion, Curvature, Edges and Thickness, driving generator masks such as edge wear and cavity dirt.
- Live Nanite displacement from the Height channel while you paint.
- Export to standard textures and a material instance beside the painted mesh.

## Chapters

1. [Installing and requirements](installing.html): what you need and how to add Gesso to a project.
2. [Getting started](getting-started.html): your first project, from selecting a mesh to the first export.
3. [The mode and its panel](mode-and-panel.html): Gesso Painting Mode, the layer panel, the brush settings and the mode's settings.
4. [Texture sets, UV channel and displacement](texture-sets.html): material slots, the UV channel, resolution, backgrounds and Nanite displacement.
5. [Layers](layers.html): paint, fill, material and text layers, masks, blend modes, opacity and the channel strip.
6. [The brush](brush.html): size, falloff, flow, spacing, straight lines, alphas, texture stamps, the dab preview and the shortcuts.
7. [Fill layers](fill-layers.html): textures, tiling, texture UVs, bombing, projections, Shapes and the alpha and grunge library.
8. [Text layers](text-layers.html): placing text, Flat and Wrap, and editing it in place.
9. [Masks and generators](masks-and-generators.html): baked maps, the mask stack, Edge Wear, Cavity Dirt, Height Gradient and Show Mask.
10. [Saving, applying and exporting](saving-and-exporting.html): projects, the exit dialog, applying and exporting.
11. [Known limits and reporting bugs](known-limits.html): what Gesso does not do yet, and how to tell us about problems.
