---
title: Masks and generators
nav_order: 10
---

# Masks and generators

A mask decides where a layer shows: white shows the layer, black hides it. In Gesso a mask is a **background** value with a **stack of effects** on top: a painted effect, and generators that follow the mesh's shape, such as wear on the edges or dirt in the cavities. This is the same idea as smart masks in Substance 3D Painter.

## Giving a layer a mask

Select the layer and click **+ Mask**. The new mask is a background of 1 under a **Paint** effect, so it hides nothing until you paint it. **- Mask** removes the mask with all its effects.

To paint the mask:

1. Tick **Paint Mask** (in the layer panel, or in the brush's Mask section).
2. Set the brush's mask **Value**: 0 hides the layer, 1 shows it.
3. Paint on the mesh.

Painting black removes the layer, painting white brings it back. The mask brush's **Mode** **Erase** removes painted mask, so the effects below the Paint effect show again, as if never painted. Each stroke is one undo step.

## The Mask section

When the active layer has a mask, the **Mask** section under the Active layer section shows:

| Control | What it does |
|---|---|
| **Mask Enabled** | Off, the mask hides nothing, without being deleted. |
| **Invert Mask** | The layer shows where the mask is black instead of white. |
| **Show Mask** | The viewport shows the mask instead of the material (see below). |
| **Background** | The mask's value under every effect: 1 shows the layer, 0 hides it. |
| **Add Mask Effect** | Adds an effect on top of the mask (and gives the layer a mask first, if it has none). |

Then the effect rows, top of the stack first. Each row has, on its first line, an **Enabled** toggle, the effect's name, and buttons to move it up, move it down and delete it; on its second line, a **blend mode**, an **opacity** and **Invert**. Click a row to show its parameters below the list.
Clicking the Paint effect's row also turns Paint Mask on.

A mask holds up to 16 effects, and at most one Paint effect. Every change to the stack is one undo step, including deleting the Paint effect (an undo brings its paint back).

> **Screenshot to add:** the Mask section of a fill layer with three effects (Edge Wear on top, Cavity Dirt, Paint), the Edge Wear row selected, and its Source, Level, Softness and Breakup parameters below.

## The effects

Edge Wear, Cavity Dirt and Height Gradient are generators: they follow the mesh, not your strokes.

| Effect | What it adds | Needs the baked maps |
|---|---|---|
| **Paint** | The painted mask: white adds, black removes, Erase brings the effects below back. | No |
| **Edge Wear** | Wear along the edges. | Yes |
| **Cavity Dirt** | Dirt in the cavities, from the baked occlusion and curvature. | Yes |
| **Height Gradient** | A gradient along an axis of the texture set's bounds. | No |

### Parameters

| Parameter | Effects | What it does |
|---|---|---|
| **Source** | Edge Wear | **Curvature** (the default) follows rounded bevels that have vertices along them, but on a low-poly mesh it smears over the faces beside the edges; **Edges** gives clean, even lines along edges tighter than the texture set's **Edge Radius** (see Baked maps below), so raise Edge Radius for wider bevels. |
| **Level** | Edge Wear, Cavity Dirt | Where the ramp from the source to the mask is centred: higher keeps less. |
| **Softness** | Edge Wear, Cavity Dirt | How wide the ramp is: 0 is a hard step. |
| **Curvature Weight** | Cavity Dirt | How much of the source is concave curvature rather than occlusion. |
| **Axis** | Height Gradient | **X**, **Y** or **Z**, in the component's own space. |
| **Start** and **End** | Height Gradient | Where the gradient is 0 and 1, as fractions of the texture set's bounds along the axis. With Start above End, it runs the other way. |
| **Breakup**, **Breakup Scale** and **Breakup Seed** | Edge Wear, Cavity Dirt, Height Gradient | A noise fixed to the object that breaks the generator up: how far (0 leaves it clean), how large, and which noise. On Edge Wear and Cavity Dirt it varies the effect only where there is some, so it never adds wear or dirt to a flat, open surface. |

While the maps are baking, Edge Wear and Cavity Dirt rows say "Waiting for the bake".

## Show Mask

Tick **Show Mask** to see the selected layer's mask in grey in the viewport, white where the layer shows. A layer with no mask, or a disabled one, shows white. The view follows every change, including mask strokes as you paint them. The dab preview is not shown while Show Mask is on. Untick it to see the material again; the mode always starts with it off.

> **Screenshot to add:** a mesh in the viewport with Show Mask on, showing an Edge Wear mask in grey.

## Baked maps

Edge Wear, Cavity Dirt and the fill layer's **Baked AO** source read four maps baked from the mesh: **Ambient Occlusion**, **Curvature**, **Edges** and **Thickness**. Each texture set bakes them in the background the first time a layer needs them, and again when the mesh, the UV channel or the bake settings change. Other material slots of the mesh still occlude: a part in front of the painted slot darkens it.

The **Baked Maps** row in the Texture set section shows the state:

| Status | Meaning |
|---|---|
| **Not baked** | Nothing has needed the maps yet. |
| **Baking (NN%)** | Baking, with a progress bar. The editor stays responsive. |
| **Baked at** *size* | Ready. |
| **Out of date, rebaking** | A bake setting changed. The old maps keep driving the masks until the new ones land. |
| **Bake cancelled** | You pressed Cancel. Masks keep using the maps held, if any. |
| **Bake failed:** *reason* | Shown in the warning colour. Press Bake to try again. |

**Bake** bakes the maps again now, without looking in the cache (not undoable). **Cancel** stops a bake.

Baked maps are cached on your computer, so reopening a project, even after an editor restart, shows them at once. They are not stored in the project, which stays small.

A bake of a dense mesh takes a while: about 14 seconds at 2048 for a 1.3 million triangle mesh on a fast GPU. On such a mesh the viewport also pauses for about half a second when a bake starts.

### Bake Settings

Expand **Bake Settings** to change how the maps are baked. Each change rebakes the maps, and is one undo step. Dragging a value rebakes only when you release it.

| Setting | What it does | Default |
|---|---|---|
| **Resolution** | The maps' size. | The texture set's, at most 2048 |
| **AO Rays** | Occlusion rays per texel: more is smoother and slower. From 1 to 256. | 32 |
| **AO Distance** | How far occlusion looks, as a fraction of the texture set's bounds diagonal. | 0.1 |
| **Edge Radius** | How close to an edge a texel counts as on it, as a fraction of the bounds diagonal. An edge rounded wider than this does not count as an edge. A part thinner than this, such as a card or a plate, reads as edge only along its rim, in a band about as wide as the part is thick; a wedge sharper than 30 degrees does not read as an edge, so use Curvature there. | 0.03 |
| **Thickness Distance** | The thickness that reads as 1, as a fraction of the bounds diagonal. | 0.25 |

## Using the baked maps in your own materials

Gesso adds a small library of material functions to your project, in `/Game/Gesso/Functions`, listed under the **Gesso** category of the material editor's palette: `MF_Gesso_BakedMaps`, and `MF_Gesso_AO`, `MF_Gesso_Curvature`, `MF_Gesso_Edges` and `MF_Gesso_Thickness` for one map each.

A material that uses them directly, added as a **material layer**, reads the texture set's baked maps: the layer's note says "Reads the baked maps". Elsewhere (in the material editor's preview, or on a mesh outside Gesso) the functions return plain neutral values: AO 1, Curvature 0.5, Edges 0 and Thickness 1.

A material that reads them only inside a Material Layer asset is not detected, and renders the neutral values.

### Example: a material with wear on the edges

1. In the material editor, make a material whose Base Colour lerps between two colours by `MF_Gesso_Edges`, and save it.
2. Open a project on a bevelled mesh and add the material with **+ Material**.
3. Wait for **Baked** in the Baked Maps row: the second colour then shows along the edges.
4. To keep the layer off some areas, click **+ Mask**, tick **Paint Mask** and paint with Value 0 where the layer should not show.
5. Export: the exported material instance matches the viewport.
