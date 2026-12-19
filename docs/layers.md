---
title: Layers
nav_order: 6
---

# Layers

Each texture set holds a stack of layers. Gesso composites them from the bottom up, channel by channel, and shows the result live on the mesh.

## The four kinds of layer

| Kind | Button | What it holds |
|---|---|---|
| **Paint** | **+ Paint** | Brush strokes. Starts empty. |
| **Fill** | **+ Fill** (Shift+N) | A flat value or a texture per channel, covering the whole layer. Only its mask is painted. See [Fill layers](fill-layers.html). |
| **Material** | **+ Material** | An Unreal Material or Material Instance, rendered onto the mesh's UVs, with its parameters editable. |
| **Text** | **+ Text** | Text you place on the mesh by clicking, then edit in place. See [Text layers](text-layers.html). |

Every new layer goes on top of the stack and becomes the active layer.

## Managing layers

- **Select** a layer by clicking its row. Strokes, fills and settings apply to the active layer, which is highlighted. Selecting is not a change: it is not an undo step and does not mark the project unsaved, as in standalone texturing tools.
- **Rename** a layer by double-clicking its name, typing, and pressing Enter (or clicking elsewhere). Escape keeps the old name.
- **Show or hide** a layer with the eye at the start of its row. A hidden layer adds nothing to the result or the export.
- **Duplicate** copies the active layer, paint and mask included, just above it.
- **Delete** deletes the active layer. The last layer of a texture set cannot be deleted.
- **Up** and **Down** move the active layer one place.

Each of these, selection aside, is one undo step (Ctrl+Z, Ctrl+Y).

### What the rows show

- Every row ends with the layer's kind: **(paint)**, **(fill)**, **(material)** or **(text)**.
- A material layer shows its state in brackets when it is not simply rendered: **waiting** (for its shaders or textures), **error**, **missing**, **refused** or **emissive clamped**.
- **M** means the layer has a mask; **M (off)** that the mask is disabled; **M (inverted)** that it is inverted.
- Fill and text layers show a line under the name when something does not work as set, for example "Base Colour: it has been deleted; it fills with its flat value.", or a note in the subdued text colour when they do something you might not expect.

![The layer list: a material layer marked "waiting" (it reads the baked maps, still baking), a text layer, the selected fill layer with M for its mask, a paint layer and the mesh's own material layer](images/layers-layer-list.png)

## Layer opacity, blend modes and channel opacity

At the top of the **Active layer** section, **Layer opacity** fades the whole layer.

Each row in the layer list also has its own opacity box, so you can fade any layer without selecting it: type a value or drag. Each change is one undo step.

Below the channel strip, each channel the layer changes has its own row with:

- a **blend mode**: how the layer combines with what is below it in this channel;
- an **opacity**: the layer's opacity in this channel only.

The blend modes are **Normal**, **Multiply**, **Screen**, **Overlay**, **Add**, **Subtract**, **Darken** and **Lighten**. The Normal channel has its own: **Normal**, **Normal Combine** and **Normal Detail**, which add the layer's bumps to those below instead of replacing them.

Dragging a slider is one undo step, however long the drag.

## The channel strip

Gesso paints seven channels: **Base Colour**, **Normal**, **Roughness**, **Metallic**, **Height**, **Ambient Occlusion** and **Emissive**.

The channel strip is a row of toggles, one per channel, at the top of the Active layer section ("Whether this layer changes ..."). A channel switched off is left alone by the layer: the layer's row and the brush's section for that channel are hidden, and strokes do not touch it.

A new layer starts with **Base Colour**, **Normal**, **Roughness** and **Metallic** on. Switch **Height**, **Ambient Occlusion** or **Emissive** on when you want to paint them. Each toggle is one undo step.

A material layer offers five channels: it renders no Height and no Ambient Occlusion.

![The Active layer section of a paint layer: Layer opacity, the channel strip with Base Colour, Normal, Roughness, Metallic and Height on, and a blend mode and opacity row for each of those channels](images/layers-active-layer.png)

## Paint layers

A paint layer holds what you paint with the brush (see [The brush](brush.html)). It has one setting of its own, **Projection**, which decides how the brush's textures are laid on the surface:

- **Planar** (the default): projected from the view, repeating once per brush width.
- **UV**: laid over the mesh's UVs by the layer's **Tiling** and **Offset**, whatever the brush size, so strokes join without seams. **Texture UVs** and **Texture Bombing** then work as they do on a fill layer (see [Fill layers](fill-layers.html)).

Projection, Tiling, Offset, Texture UVs and Texture Bombing change only strokes painted afterwards. Paint already on the layer stays as it is.

## Masks

Any layer can have a mask that hides it in places. **+ Mask** gives the active layer a mask, **- Mask** removes it with all its effects, and **Paint Mask** makes the brush paint the mask instead of the layer's channels. See [Masks and generators](masks-and-generators.html).

## Material layers

A material layer renders an Unreal Material or Material Instance onto the mesh, through the mesh's UVs, and lets you paint on top of it, mask it, and tweak its parameters. It is how you bring an existing material into a Gesso project.

### Adding a material layer

1. Click **+ Material**.
2. In the **Add Material Layer** dialog, choose a Material or Material Instance. The dialog starts at the slot's own material. It does not block the editor, so you can browse the Content Browser while it is open.
3. Click **OK**.

The layer appears on top of the stack. It shows **waiting** until its shaders and textures are ready, then the material.

When you start a **New Project** on a mesh whose slots already have materials, each texture set starts with a material layer of its slot's material, under the empty paint layer. A slot on one of the engine's placeholder materials (WorldGridMaterial or DefaultMaterial) gets no material layer; you can still add either with **+ Material** if you want it. Such a starting layer does not count as paint: if you leave without changing anything, Gesso asks nothing and leaves the slot's material alone. Once you change the texture set, it becomes a normal layer.

### Tiling, Offset and Texture Bombing

Material layers take **Tiling** and **Offset**, which repeat and shift the texture coordinates the material sees, and **Texture Bombing**, with the same settings as on a [fill layer](fill-layers.html#texture-bombing), to hide the repeats of the material's textures. The material is rendered once for each bombing copy, with its normals turned to match, so a bombed layer takes about three times as long to render. The first time you bomb a material, the layer shows **waiting** for a moment while its bombed version compiles.

A material that makes its own coordinates (world position, triplanar, screen space) is neither tiled nor bombed.

These sliders update the viewport while you drag, and the whole drag is one undo step.

### Material parameters

After the layer's own settings, the collapsible **Material parameters** section lists the material's parameters, grouped as in the material. Edit a scalar, a colour, a vector, a texture or a static switch, and the layer renders again when you let go. Each edit is one undo step. The arrow beside a changed parameter follows the source material's value again. Some parameter types are shown read-only.

### Keeping in step with the source

- When you edit and apply the source material, or reimport a texture it uses, the layer renders again by itself.
- **Refresh** renders the layer again from its source as it is now. Use it after you edit a Material Layer asset or a parameter collection the material uses, after you move the actor (for a material that uses world position), or after a missing source comes back. Refresh is not undoable.
- If the source material is moved, Gesso follows it.
- If it is deleted, the **Missing Source Materials** dialog lists the layer and offers **Keep the layer**, **Delete the layer** or **Replace with** another material. A kept layer renders nothing and blocks export and apply until you fix it or hide it. **Replace with** is also offered in the layer's settings when its source is missing, in error or refused.

### What a material layer renders

- Base Colour, Normal, Roughness, Metallic and Emissive. Ambient Occlusion and Height are not rendered: paint them on other layers.
- A material that uses time (a Panner, say) is captured at time zero, in the layer and in the export, and the layer says so.
- Masked and translucent materials render as opaque, and the layer's opacity is then ignored.
- A material that reads the camera (Camera Vector, Fresnel, Screen Position) looks different from the viewport, because Gesso renders it from its own view.
- A Surface material is needed. Gesso refuses non-Surface materials, materials that sample a runtime virtual texture, transient materials, and the project's own exported material.

A material layer is saved as a reference to its source and its parameter changes, not as pixels, so it renders again when you open the project.
