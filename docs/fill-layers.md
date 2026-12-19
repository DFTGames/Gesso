---
title: Fill layers
nav_order: 8
---

# Fill layers

A fill layer covers the whole texture set at once: each channel it changes gets one flat value or a texture. You never paint a fill layer's channels; you paint its **mask** to decide where it shows, or let mask generators decide (see [Masks and generators](masks-and-generators.html)).

Add one with **+ Fill**, or Shift+N with the focus in the viewport. While it is selected, there is no brush unless you tick **Paint Mask**.

## Values and textures

Each channel switched on in the layer's channel strip has a row with a **Source**:

- **Flat** fills the channel with one value (a colour swatch, or a number).
- **Texture** fills it from a texture, repeated by the layer's **Tiling** and shifted by its **Offset**. The flat value is still kept: the channel uses it while the texture cannot be used.
- **Baked AO** (on the Ambient Occlusion row only) fills it from the texture set's baked occlusion. The flat value is used until the maps are baked. See [Masks and generators](masks-and-generators.html#baked-maps).

A fill with a height map as its Height texture displaces or lights the whole mesh at once, with no stroke.

Gesso keeps track of the textures a fill uses:

- Reimport a texture and the fill updates by itself within a moment.
- Delete a texture and the channel falls back to its flat value. A line under the layer's name in the list says so, for example "Base Colour: it has been deleted; it fills with its flat value." When the texture comes back under the same path, the fill uses it again.

### sRGB textures on data channels

Base Colour and Emissive textures are read as colours, with the sRGB decode. The other channels (Normal, Roughness, Metallic, Height and Ambient Occlusion) read the texture's stored values as data, without the decode, even if the texture has sRGB ticked. The layer's row then shows a note in the subdued text colour, for example "Roughness: the texture is sRGB; its stored values are read as data, without the sRGB decode." This is usually what you want for a mask or a height map that was imported as a colour texture.

## Tiling and Offset

The **Tiling, Offset** row shows when the layer uses a texture or a Shape.

- **Tiling** (U and V): how many times the textures repeat across the UVs. The slider reaches 16; type a value up to 100 (and down to 0.01).
- **Offset** (U and V): shifts the textures. 1 is a whole repeat, so it wraps to 0.

## Texture UVs

The same row holds **Texture UVs**: the mesh's UV channel the textures are sampled at. Ready-made maps are usually made for channel 0, so leave it at 0 unless you know a map was made for another channel. It matters when the project paints a channel other than 0 (see [Texture sets, UV channel and displacement](texture-sets.html#the-uv-channel)): a map made for channel 0 then still lines up as it would in a hand-made material.

The list labels each channel: **(painted)** for the channel the project paints, **(generated)** for a lightmap channel the engine generates, and **(missing)** for a channel the mesh does not have. A fill on a missing channel uses its flat values.

Texture UVs is not offered under Planar or Cylindrical projection, which do not use the UVs.

## Texture bombing

Large tiled surfaces show their repeats as a grid. **Texture Bombing** breaks that up: each texel blends three randomly turned and shifted copies of the layer's textures, laid on a hexagonal grid. Every channel of the layer breaks up alike, so a stone in the colour is the same stone in the normal and the roughness. Channels on Flat or Baked AO are not bombed. [Material layers](layers.html#tiling-offset-and-texture-bombing) take the same settings.

| Setting | What it does | Range | Default |
|---|---|---|---|
| **Texture Bombing** | Turns bombing on. | | Off |
| **Rotation** | The largest random turn of a copy, in degrees. | 0 to 180 | 180 |
| **Scale Variation** | How much the copies' sizes vary at random. | 0 to 1 | 0 |
| **Blend Contrast** | How sharp the transitions between copies are: 0 is soft and wide, 1 sharp. | 0 to 1 | 0.5 |
| **Seed** | Picks a different random layout. | 0 to 9999 | 0 |

Tips:

- For textures with a direction, such as wood grain or brushed metal, set **Rotation** to 0. The pattern still stops repeating, and the grain keeps running one way.
- Normal maps stay lit consistently: a bump on a turned copy is still lit from the side that faces the light.
- With bombing on, dragging **Offset** slides each copy in its own turned direction while the cells stay put. That is expected.
- On a texture that is not square, or with different U and V Tiling, a bombed normal map may light slightly off.

![The same rock texture on a large plane at Tiling 8, side by side: with Texture Bombing off the grid of repeats shows, with it on there is no visible grid](images/fill-layers-texture-bombing.png)

## Projection

By default a fill lays its textures over the mesh's UVs. **Projection** offers two more ways, useful for decals, logos and labels, and for meshes whose UVs do not suit the texture:

- **UV** (the default): over the mesh's UVs.
- **Planar**: projected from a rectangle you place on the mesh, like a decal. Choose it for a logo on a car door, a sign on a wall, a stain on a floor.
- **Cylindrical**: wrapped round an axis. Choose it for rings, barrels, pipes, bottles and columns, where a planar projection would stretch at the sides.

### Placing the projection

Under Planar and Cylindrical, the projection is placed with the engine's transform gizmo, which appears when the layer is selected. As with the engine's own gizmo, the viewport's transform buttons or W, E and R switch it between its arrows (move), rings (rotate) and scale handles. Drag them: the projection follows live, and each drag is one undo step. The panel's fields follow the gizmo. While the projection's gizmo shows, the selected actor's own gizmo is hidden.

**Place on Surface** is faster:

1. Click **Place on Surface**.
2. Click the mesh. The projection moves there, facing the surface and upright as seen.

To cancel, press Escape, click off the mesh, or click the button again. Escape cancels wherever the keyboard focus is (a text field you are typing in takes it first, to put its text back) and does nothing else, so it does not clear the level's selection. While placing, the brush does not paint.

For Cylindrical, Place on Surface lays the axis along the view's up, and centres the image on the point you click: with an **Angle** below 360, the band reaches equally far round both sides of the click, whatever Angle you set then or later. A horizontal pipe clicked from an ordinary view therefore gets a vertical axis: turn the view, or the gizmo, to lay the axis along the pipe.

![A Planar fill with a logo Shape on a cylinder, the layer selected, showing the projection's transform gizmo and the panel's Position, Rotation and Size fields](images/fill-layers-planar-logo.png)

### Projection settings

Position, Size, Radius, Height and Depth are in the mesh's own units, so the projection moves and scales with the actor.

| Setting | Projection | What it does | Default |
|---|---|---|---|
| **Position** | Both | Where the projection's frame sits (X, Y, Z). | |
| **Rotation** | Both | How the frame is turned (Roll, Pitch, Yaw, in degrees). Planar projects along the frame's Z; Cylindrical wraps round it. | |
| **Size** | Planar | The projected rectangle's width and height. | 100 x 100 |
| **Radius** | Cylindrical | The cylinder's radius. Match it to the mesh's radius, or the image stretches or squashes round it. | 50 |
| **Height** | Cylindrical | The image's length along the axis. | 100 |
| **Angle** | Cylindrical | How far round the cylinder the image reaches, from 1 to 360 degrees, centred on the frame's X (the point clicked with Place on Surface). | 360 |
| **Repeat** | Both | Off: nothing shows outside the image, as a decal. On: the image repeats; on a cylinder, along the axis only. | Off |
| **Depth** | Both | How far the projection reaches along its axis, centred on the frame. Beyond it the layer is transparent. | 100 |
| **Back-face Culling** | Both | Leaves out faces turned away from the projection, so it does not show through to the far side. | On |
| **Facing** | Both | How gradually the projection fades on faces turned away from it, from 0 (a hard edge) to 1. | 0.2 |

On a cylinder, Radius sets the image's proportions; it does not move the mapping. For more copies round a cylinder, raise **Tiling**, not Repeat.

## Shapes

A **Shape** limits where a fill layer shows, without painting a mask. It multiplies the layer's coverage and is placed by the layer's projection, Tiling and Offset, like its textures.

| Shape | Where the layer shows |
|---|---|
| **None** | Everywhere (the default). |
| **Library** | Where a grunge or alpha from Gesso's library is white. Pick it in the **Shape Image** row. |
| **Texture** | Where a texture's alpha is (or, without alpha, its brightness). Pick it in the **Shape Texture** row. |

A Texture Shape that cannot be used leaves the layer showing nowhere, and a line under the layer's name in the list says why. A library Shape the library lacks draws no Shape, and a line under the layer's name says "The shape ... is not in the library."

Switching the Shape to None or Texture and back keeps the last library pick.

### Grunges or alphas?

The **Shape Image** picker lists the grunges first, then the brush alphas.

- **Grunges**, **surface imperfections** and **patterns** are seamless and made to tile, as in standalone texturing tools. Use them under UV, or under Planar with **Repeat** on, to break up a whole surface: dirt, rust, dust, a weave.
- **Alphas** are single shapes with an empty margin. Use them under Planar with **Repeat** off, as a decal: one star, one splatter, one rivet.

| Group | Images |
|---|---|
| **Grunges** | Grunge, Grunge Coarse, Scratches, Scratches Directional, Dust, Rust |
| **Surface imperfections** | Spots, Fingerprints 1 to 3, Scratches 1 to 5, Smear 1 and 2, Surface 1 to 6, from ambientCG (public domain, CC0) |
| **Patterns** | Weave, Hex Grid, Perforation, Diamond Plate, Diamond Plate Crisscross (classic checker tread plate) |

The alpha groups are listed in [The brush](brush.html#the-alpha-library).

![The Shape Image picker open on a fill layer: the Grunges and Surface imperfections groups at the top of the list, and further down the Patterns group, followed by the brush alphas](images/fill-layers-shape-image-picker.png)

### Example: a logo on a door

1. Add a fill layer with **+ Fill**.
2. Set **Projection** to **Planar**.
3. Set **Shape** to **Texture** and pick the logo texture (with alpha).
4. Set Base Colour's **Source** to **Texture** and pick the logo's colour texture (or a flat colour).
5. Click **Place on Surface** and click the door.
6. Adjust **Size** and the gizmo, and raise **Facing** to fade the logo where the door curves away.
