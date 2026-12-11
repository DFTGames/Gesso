---
title: Getting started
nav_order: 3
---

# Getting started

This chapter takes you from a mesh in your level to an exported material, in a few minutes. Every step is covered in more detail in the later chapters.

## Before you start

- Place a static mesh in your level. Any mesh with a UV channel will do. A mesh with clean, non-overlapping UVs gives the best results. Where UVs overlap, paint shows in every overlapping place.
- Work on a copy of the mesh asset if you want to try **To the mesh** later. Never on engine content: Gesso refuses **To the mesh** on engine meshes, which other projects share (**To this instance only** still works).

## 1. Enter Gesso Painting Mode

Click the **Gesso** button in the Level Editor's main toolbar. You can also pick **Gesso Painting** from the editor's mode selector. The mode's panel opens. With no project open, it reads "No painting project is open: select a static mesh, then use Open Project or New Project."

## 2. Start a project

1. Click the mesh in the viewport to select it.
2. In the panel, click **New Project** and choose **One Texture Set per Material Slot** (the usual choice). Choose **Whole Mesh** instead to paint every material slot as one texture set.

Gesso creates a project named after the mesh (for example `GessoP_SM_Crate`) and opens it. The project stays in memory until you save it.

Each material slot gets a texture set. If a slot already has a material, its texture set starts with a **material layer** showing that material, with an empty paint layer above it. A slot with no material, or with one of the engine's placeholder materials (WorldGridMaterial, the checker the engine draws when a slot has none, or DefaultMaterial), starts with the empty paint layer only. The paint layer is selected, so the brush is live at once: move the cursor over the mesh and you see the brush.

![The Gesso panel right after New Project on a rock with one material: the project name, the Slot row, a paint layer selected above the rock's material layer, and the brush circles over the rock](images/getting-started-new-project.png)

## 3. Paint a stroke

1. Hover over the mesh. The two circles show the brush size and its full-strength core, and the hover preview shows exactly what a click would paint.
2. Below the layer panel, in the brush settings, set the **Base Colour** colour, and the **Roughness** and **Metallic** values if you like.
3. Drag on the mesh to paint. Press `]` and `[` to make the brush larger and smaller.
4. Press Ctrl+Z to undo a stroke and Ctrl+Y to redo it.

A new layer changes four channels: Base Colour, Normal, Roughness and Metallic. Switch Height, Ambient Occlusion or Emissive on in the layer's **channel strip** to paint them too (see [Layers](layers.html#the-channel-strip)).

## 4. Add a fill layer

1. Click **+ Fill** (or press Shift+N with the cursor in the viewport). A fill layer appears on top of the stack and fills the whole mesh at once.
2. In the **Active layer** section, set its Base Colour, or set a channel's **Source** to **Texture** and pick a texture.
3. Click **+ Mask**, then tick **Paint Mask** and paint with **Value** 0 to hide the fill where you paint (see [Masks and generators](masks-and-generators.html)).

While a fill layer is selected without Paint Mask, there is no brush: the viewport selects and moves actors as usual.

## 5. Save the project

Click **Save Project**. The project asset is saved in `/Game/Gesso/Projects`. It keeps every layer, mask and setting, so you can come back and keep painting.

## 6. Export or apply

You have two ways to get a material out of Gesso:

- **Export** writes the textures and a material instance beside the mesh, in a `Materials` folder, and leaves them unsaved. Use it to check the result or update the assets while you work.
- **Applying** exports, saves everything and puts the material on the mesh. You apply when you leave the project: click the **Gesso** toolbar button again to leave the mode, choose **To this instance only** in the dialog that opens, and click **Leave**. See [Leaving a project: the exit dialog](saving-and-exporting.html#leaving-a-project-the-exit-dialog).

The painted mesh now wears an ordinary material instance with ordinary textures. Nothing at runtime depends on Gesso.

Next: [The mode and its panel](mode-and-panel.html).
