---
title: Known limits and reporting bugs
nav_order: 12
---

# Known limits and reporting bugs

This page lists what Gesso does not do yet, or does in a way you might not expect.

## Platform

- Gesso runs on **Unreal Engine 5.9 and 5.8, Windows 64-bit** only. It is developed and tested mainly on 5.9; the 5.8 version is built from the same code and has every feature.
- It is tested in projects with Substrate on. Other renderer set-ups may work but have not been tested.
- Do not open one project in two engine versions: assets saved by a newer engine cannot be read by an older one.

## Meshes and UVs

- Only **static mesh components** can be painted, one at a time. Instanced and spline mesh components, and skeletal meshes, cannot.
- Where UVs **overlap**, paint appears in every overlapping place, whichever of them you paint on. A texture stamp, or a Normal value, on overlapping UVs follows one of those places, so it may not line up with the face you painted. Choose a UV channel without overlap (see [The UV channel](texture-sets.html#the-uv-channel)).
- UVs outside 0 to 1 cannot be painted there; Gesso tells you how much of the mesh that affects.
- Starting a session on a **very large mesh** (over a million triangles) is slow, and Gesso says so.
- Meshes over 4 million triangles cannot be painted, nor can meshes without source data (cooked or stripped assets).
- Where UV islands touch with no gap between them, Height to Normal can show a thin ridge along the border.

## Displacement

- Displacement from Height moves **Nanite** meshes only, and needs Nanite tessellation turned on in the project.
- On hard edges and UV seams, displaced faces move apart and leave cracks.
- A component set to draw without Nanite does not displace with the applied material, though the preview does.

## Material layers

- A material layer renders no Height and no Ambient Occlusion.
- Animated materials are captured at time zero.
- Masked and translucent materials render as opaque.
- Materials that use the camera (Camera Vector, Fresnel, Screen Position) look different from the viewport.
- A material that uses world position keeps the look it had when rendered after you move the actor, until you click **Refresh**.
- A material that makes its own coordinates (world position, triplanar, screen space) does not follow the layer's Tiling, Offset and Texture Bombing.
- A bombed material layer takes about three times as long to render, and the first time a material is bombed it waits while its bombed version compiles.
- The material's own parameters render when you let go of their sliders, not while you drag.
- A material reading the baked maps only inside a Material Layer asset is not detected, and sees neutral values.
- In a project using Substrate's adaptive GBuffer format (`r.Substrate.ProjectGBufferFormat=1`), material layers can come out darker than the source material.

## Fill and text layers

- A Cylindrical projection's **Radius** sets the image's proportions; a wrong Radius stretches the image rather than moving it.
- **Place on Surface** lays a Cylindrical axis along the view's up, not along the part.
- A bombed normal map on a texture that is not square, or with different U and V Tiling, may light slightly off.
- Wrap text longer than once round the part is scaled down to fit.
- Wrap text follows the surface where you click. Click on a ring's widest line: a click well above or below it tilts the text, and on an uneven ring the line can bow slightly round the part.

## Performance

- Layers are held on the GPU while you paint, and a 4096 texture set with many layers needs a lot of video memory. Past **Layer GPU Memory (MiB)**, Gesso moves the layers least recently used to system memory, at the cost of short pauses when they are needed again.
- The dab preview costs more with a very large brush, and on meshes made of a few very large triangles.
- Baking the maps of a dense mesh takes several seconds, and the viewport pauses for about half a second when a bake starts on such a mesh.

## Undo

- Strokes and layer changes are undoable. Brush settings, texture set settings (Height to Normal, Tessellation, Emissive Intensity, backgrounds), **Bake** and **Refresh** are not.
- Undo history is limited by the memory set in **Settings > Undo**: past it, the oldest strokes can no longer be undone.

## Reporting a bug

If something does not work as it should, [open a bug report](https://github.com/DFTGames/Gesso/issues/new/choose) and fill in the form. Search the existing issues first, in case it has been reported already.

The most useful reports give:

- the **Gesso version** (shown for Gesso in **Edit > Plugins**) and the **Unreal Engine version**;
- the **steps** that lead to the problem, from opening the project;
- what you **expected** and what **happened instead**, with a screenshot or a short video;
- the relevant part of the **editor log** if the editor crashed or showed an error. The log is in your project's `Saved/Logs` folder; Gesso's lines start with `LogGesso`;
- your **GPU** and Windows version.

## Questions and ideas

- Ask questions in [Discussions, under Q&A](https://github.com/DFTGames/Gesso/discussions/categories/q-a).
- Suggest features in [Discussions, under Ideas](https://github.com/DFTGames/Gesso/discussions/categories/ideas), where others can upvote them.
- See what is planned, and vote with a reaction on the items you want, on the [roadmap board](https://github.com/orgs/DFTGames/projects/3/views/2).
