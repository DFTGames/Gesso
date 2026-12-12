---
title: Masks and generators
nav_order: 10
---

# Masks and generators

A mask decides where a layer shows: white shows the layer, black hides it. In Gesso a mask is a **background** value with a **stack of effects** on top: a painted effect, and generators that follow the mesh's shape, such as wear on the edges or dirt in the cavities. This is the same idea as smart masks in standalone texturing tools.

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
| **Add Mask Effect** | Adds an effect to the mask (and gives the layer a mask first, if it has none). A generator goes just below the Paint effect, so what you paint by hand stays on top of it; anything else goes on top of the stack. |

Then the effect rows, top of the stack first. Each row has, on its first line, an **Enabled** toggle, the effect's name, and buttons to move it up, move it down and delete it; on its second line, a **blend mode**, an **opacity** and **Invert**. Click a row to show its parameters below the list.
Clicking the Paint effect's row also turns Paint Mask on.

A mask holds up to 16 effects, and at most one Paint effect. Every change to the stack is one undo step, including deleting the Paint effect (an undo brings its paint back).

![The Mask section of a fill layer with three effects, Paint on top, then Cavity Dirt and Edge Wear; the Edge Wear row is selected and its Source, Edge Radius, Level, Softness and Breakup parameters show below](images/masks-and-generators-mask-section.png)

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
| **Source** | Edge Wear | **Curvature** (the default) reads how the surface bends within the texture set's **Edge Radius** of each point: a bevel rounded about as tightly as Edge Radius reads strongly, a wider one more faintly (lower **Level** for it), and a sharp edge as a band about Edge Radius wide, while flat faces stay clean. **Edges** gives one even band along each edge or bevel rounded more tightly than Edge Radius, fading onto the faces, and misses wider bevels. |
| **Edge Radius** | Edge Wear, and Cavity Dirt with a Curvature Weight above 0 | The texture set's bake setting, the same as in Bake Settings (see Baked maps below): changing it here changes it for the whole texture set and rebakes the maps. It sets how wide a band along a sharp edge reads as edge, and how far around each point Curvature looks. |
| **Level** | Edge Wear, Cavity Dirt | Where the ramp from the source to the mask is centred: higher keeps less. |
| **Softness** | Edge Wear, Cavity Dirt | How wide the ramp is: 0 is a hard step. |
| **Curvature Weight** | Cavity Dirt | How much of the source is concave curvature rather than occlusion. |
| **Axis** | Height Gradient | **X**, **Y** or **Z**, in the component's own space. |
| **Start** and **End** | Height Gradient | Where the gradient is 0 and 1, as fractions of the texture set's bounds along the axis. With Start above End, it runs the other way. |
| **Breakup**, **Breakup Scale** and **Breakup Seed** | Edge Wear, Cavity Dirt, Height Gradient | A noise fixed to the object that breaks the generator up: how far (0 leaves it clean), how large, and which noise. On Edge Wear and Cavity Dirt it varies the effect only where there is some, so it never adds wear or dirt to a flat, open surface. |

While the maps are baking, Edge Wear and Cavity Dirt rows say "Waiting for the bake".

### Example: worn paint over bare metal

A layer's mask decides where that layer covers the layers below, so wear that shows the metal under a coat of paint is two layers: the metal below, and the paint above it, its mask taking the paint off the edges.

1. Click **+ Fill** and make the layer bare metal: Metallic 1, Roughness about 0.3, and a grey Base Colour.
2. Click **+ Fill** again for the paint, which goes on top: Metallic 0 and the paint's colour and Roughness.
3. With the paint layer selected, click **Add Mask Effect** and pick **Edge Wear** (it gives the layer a mask first). Edge Wear needs the baked maps: the first time, its row says "Waiting for the bake" until they are ready.
4. Tick the Edge Wear row's **Invert**. The effect is white on the edges, so inverted it takes the paint off there and the metal shows through.
5. Lower **Level** to wear more paint away, raise it to wear less; use **Softness** and **Breakup** to roughen the border.

There are two other ways to get the same result: leave the effect as it is and tick **Invert Mask**, or put the metal on top instead, with an Edge Wear mask that is not inverted, so the metal shows only on the edges. Edge wear generators in standalone texturing tools work the same way: on a layer above the paint, as they are; on the paint itself, inverted.

#### With a coat of primer

Real paint often wears through to a primer before the metal. Add a primer layer between the two, with a mask of its own:

1. Click **+ Fill**. The new layer goes on top of the stack, so press **Down** once to put it between the metal and the paint. Give it the primer's colour, for example a dull red or grey.
2. Click **Add Mask Effect**, pick **Edge Wear** and tick its **Invert**, as for the paint.
3. Set the primer's **Level** higher than the paint's, for example 0.65 against the paint's 0.5. Higher keeps less wear, so the primer is taken off only on the sharpest part of the edges, inside the band where the paint is gone.

The edges then read paint, then a band of primer, then bare metal at the edge itself. To keep the bands nested, change only **Level** between the two Edge Wear effects: keep their **Source**, **Softness**, **Breakup**, **Breakup Scale** and **Breakup Seed** the same. If any of those differ, the metal can show in places where the paint has not worn away, with no primer between.

## Show Mask

Tick **Show Mask** to see the selected layer's mask in grey in the viewport, white where the layer shows. A layer with no mask, or a disabled one, shows white. The view follows every change, including mask strokes as you paint them. The dab preview is not shown while Show Mask is on. Untick it to see the material again; the mode always starts with it off, and so does every new project.

![Show Mask ticked: a cube shows its Edge Wear mask in grey, white along the edges and black on the faces](images/masks-and-generators-show-mask.png)

## Baked maps

Edge Wear, Cavity Dirt and the fill layer's **Baked AO** source read four maps baked from the mesh: **Ambient Occlusion**, **Curvature**, **Edges** and **Thickness**. Each texture set bakes them in the background the first time a layer needs them, and again when the mesh, the UV channel or the bake settings change. Other material slots of the mesh still occlude: a part in front of the painted slot darkens it.

The **Baked Maps** row in the Texture set section shows the state:

| Status | Meaning |
|---|---|
| **Not baked** | Nothing has needed the maps yet. |
| **Loading baked maps** | Reading maps baked before from the cache. After an editor restart this can take a few seconds. While older maps are held, it reads **Out of date, loading**. |
| **Baking (NN%)** | Baking, with a progress bar. The editor stays responsive. |
| **Baked at** *size* | Ready. |
| **Out of date, rebaking** | A bake setting changed. The old maps keep driving the masks until the new ones land. |
| **Bake cancelled** | You pressed Cancel. Masks keep using the maps held, if any. |
| **Bake failed:** *reason* | Shown in the warning colour. Press Bake to try again. |
| **Cannot paint:** *reason* | The texture set cannot be painted, for example because its slot has no UVs inside 0 to 1. Shown in the warning colour; **+ Mask** and **Bake** are greyed out, and so are the entries of the **Add Mask Effect** menu; their tool tips give the reason. |

**Bake** bakes the maps again now, without looking in the cache (not undoable). **Cancel** stops a bake.

Baked maps are cached on your computer, so reopening a project, even after an editor restart, shows them at once. They are not stored in the project, which stays small.

A bake of a dense mesh takes a while: about 17 seconds at 2048 for a 1.3 million triangle mesh on a fast GPU. On such a mesh the viewport also pauses for about half a second when a bake starts.

### Bake Settings

Expand **Bake Settings** to change how the maps are baked. Each change rebakes the maps, and is one undo step. Dragging a value rebakes only when you release it.

| Setting | What it does | Default |
|---|---|---|
| **Resolution** | The maps' size. | The texture set's, at most 2048 |
| **AO Rays** | Occlusion rays per texel: more is smoother and slower. From 1 to 256. | 32 |
| **AO Distance** | How far occlusion looks, as a fraction of the texture set's bounds diagonal. | 0.1 |
| **Edge Radius** | How wide a band along a sharp edge reads as edge, and how far around each point Curvature looks, as a fraction of the bounds diagonal. The Edges map reads a bevel narrower than this as one even band, and misses an edge rounded wider than this. On a low-poly curved surface Curvature reads the creases between its faces: raise Edge Radius towards the faces' width for a smoother reading. A part thinner than this, such as a card or a plate, reads as edge only along its rim, in a band about as wide as the part is thick; a wedge sharper than 30 degrees does not read as an edge, and Curvature reads it as flat too. | 0.03 |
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
