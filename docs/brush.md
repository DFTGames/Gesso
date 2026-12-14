---
title: The brush
nav_order: 7
---

# The brush

The brush is live while a paint layer is selected, or while **Paint Mask** is ticked on any layer. Its settings appear under the layer panel. They are remembered when you leave the mode and across editor restarts, except Paint Mask, which is off whenever the mode starts. Opening an existing project keeps them as they are. A new project starts every brush setting at its default (see the tables below), with Paint Mask and Show Mask off; that includes the project Gesso creates when you start painting a mesh that has none, and Ctrl+Z there does not bring the last project's brush back.

Brush settings are not undoable (Ctrl+Z undoes strokes and layer changes, not brush settings), with one exception: a turn or Flow change made with Ctrl + left drag is one undo step.

## The indicator and the dab preview

Over the mesh, the brush shows two circles: the outer one is the brush's size, the inner one its full-strength core. With an image alpha there is no inner circle (the alpha's own greys set its edge), and the alpha's outline is drawn beside the outer circle and turns with it. The circles go when the cursor leaves the mesh, as the preview does.

While the brush is live, the hover also shows the **exact dab a click would paint** (a dab is one stamp of the brush along a stroke), through the whole layer stack, with its blend modes and masks. The preview is never saved, exported or undone. It goes away when the cursor leaves the mesh or the viewport, and after a click until you really move the cursor again: with the mouse still after a stroke, it stays away, so you can look at what you painted. With Tessellation on and Height painting, the preview hides while the cursor moves and comes back a moment after it rests.

![The brush over a painted cylinder with the Scratches alpha turned 35 degrees: the brush circle, the alpha's outline and the dab preview showing the scratches before the click](images/brush-hover-preview.png)

## Brush

| Setting | What it does | Default |
|---|---|---|
| **Size** | The brush size, relative to the mesh. | 0.25 |
| **Strength** | How strong the brush is, from 0 to 1. Overlapping dabs build up to this strength. | 1 |
| **Falloff** | How hard the edge of the round brush is, from 0 to 1: higher values give a harder edge and a larger inner circle. It applies only with Alpha **None**: while an image alpha is in effect the row is greyed (its tool tip says why), since the alpha's own greys are its falloff. | 0.5 |
| **Specify Radius** and **Radius** | In the section's advanced options: tick Specify Radius to set an exact radius in world units instead of Size. | Off |

## Stroke

| Setting | What it does | Default |
|---|---|---|
| **Flow** | How much each dab adds, from 0 to 1. Overlapping dabs build up to the brush strength. | 1 |
| **Spacing** | The distance between dabs, as a fraction of the brush diameter, from 0.02 to 1. | 0.15 |
| **Fixed Angle** | A tick box and an angle (0 to 360 degrees) in one row. While ticked, every drag paints a straight line at that angle on screen, through the point you press: see [Straight lines](#painting-straight-lines). The angle is counter-clockwise from the screen's right, as the alpha's Angle turns: 0 runs across the screen, 90 up it. | Off, 0 |
| **Fill Angle** | How far a face may turn from the clicked one and still be filled by a planar fill (Ctrl + Alt + click), from 0 to 45 degrees: see [Filling a flat face](#filling-a-flat-face). | 1 |

## Painting straight lines

Hold **Shift** when you press, then drag: the stroke takes its direction from your first movement (the first 4 pixels, scaled with the display's DPI), in any direction on screen, and then keeps to that straight line however your hand wanders. The line runs both ways from the press, and its dabs follow the surface under it, over curves and bumps alike.

- Only Shift at the press counts: letting it go during the drag keeps the line to the end, and pressing it mid-drag starts no line.
- A Shift click without moving joins the last stroke's end to the click (see [Joining to the last stroke](#joining-to-the-last-stroke)).
- With **Fixed Angle** ticked in the Stroke settings, every drag keeps to that angle from the start, Shift or not.
- The mask brush follows the same rules. Ctrl + left drag still turns the brush and changes Flow (it starts no line), and a text layer's stamp, placed by a click, is not affected.

![A straight Shift + drag stroke painted diagonally across a cylinder, bending round its curve, with the brush circles at its end](images/brush-straight-line.png)

### Joining to the last stroke

Hold **Shift** and click, without dragging, to paint a straight stroke from where your last stroke ended to the point you click, as in standalone texturing tools. The join follows the surface as seen from the camera (the displaced surface too, with Tessellation on), keeps the brush's spacing, ends at the click and is a single undo step. A join shorter than half the spacing paints nothing.

- **Chains.** Shift-click again to carry on from the point you last clicked, for example to draw an outline or a zigzag.
- **Click or drag.** A Shift press counts as a click while the cursor stays within 4 pixels of it (scaled with the display's DPI); move further and it is a Shift drag, a straight line from the press, as above.
- **Fixed Angle** does not apply to a join: it always goes straight to the click.
- **After a camera move**, the join still starts from the same point on the mesh, as long as that point is on screen and not hidden behind the mesh.
- **Undo** does not break the chain: a Shift click after undoing a stroke still joins from that stroke's end.

A Shift click paints a single dab, as a plain click does, when there is nothing to join:

- no stroke yet since the brush started (entering the mode or opening or starting a project restarts it, and so can selecting another layer);
- the last stroke was on another layer, texture set or mesh, or painted the mask where this click paints channels (or the reverse);
- the last stroke's end is now off screen or hidden.

The mask brush joins the same way. With Ctrl held as well, the press turns the brush and changes Flow as usual (no join), and on a text layer a Shift click places the text, as a plain click does.

## Filling a flat face

While the brush is live (a paint layer selected, or any layer with **Paint Mask** ticked; not a text layer, whose stamp is placed by a plain click), hold **Ctrl** and **Alt** and click on the mesh to fill the face under the cursor and every touching face that lies in the same plane, in one go. A flat panel made of many triangles fills as one, with crisp edges where the surface turns: handy for panels, plates, trims and flat decals.

- **Which faces.** The fill spreads across shared edges to every face within the **Fill Angle** (Stroke settings, 1 degree by default) of the face you clicked. Each face is compared with the clicked one, so the fill never creeps round a curve; raise the angle to take in slightly bent panels. It crosses UV seams and hard edges, and stops at faces of another texture set.
- **What it paints.** What a stroke would paint there: the layer's channels that are switched on, with the brush's values and textures, or the mask with **Paint Mask** ticked (**Erase** included). The whole face fills, hidden parts too: the brush's **Strength** applies, but its Falloff, Flow and alpha do not.
- **Undo.** Each fill is one undo step, **Planar Fill**.
- **Shared texels.** Where two faces share the same UVs (overlapping or mirrored islands), filling one paints the other too, as with the brush.

While Ctrl and Alt are held, the dab preview is hidden. A Shift click after a fill paints a single dab rather than joining a stroke made before it.

Use the left Alt key. AltGr does not fill, so typing `[` and `]` with AltGr still changes the brush size.

## Channels

Below the Mask section, the brush shows one section per channel that the active layer has switched on in its [channel strip](layers.html#the-channel-strip). Each has a **Source**:

- **Flat** paints one value: a **Colour** for Base Colour and Emissive, a **Direction** for Normal, a **Value** for Roughness, Metallic, Height (from -1 to 1) and Ambient Occlusion.
- **Texture** stamps a **Texture** along the stroke. The flat value is then used where the texture cannot be used. A Texture source with no texture picked is not painted, and the stroke says so.

With no saved settings, the brush paints white Base Colour, a flat Normal, Roughness 0.5, Metallic 0, Height 0.5, Ambient Occlusion 1 and black Emissive.

A flat Normal **Direction** is set relative to the view where the stroke starts: X points to the view's right, Y down the screen and Z out of the surface. The same value points the same way on every UV island, mirrored ones included.

### Texture stamps

A texture stamp on a paint layer with **Projection** set to **Planar** (the default):

- is centred on the stroke's first dab, and upright as the texture looks from the view you click in (its top row at the top of the screen);
- repeats once per brush width, and continues along the stroke without a seam;
- is not turned by the alpha's **Angle** or by **Follow Stroke**.

With **Projection** set to **UV**, the brush's textures are laid over the mesh's UVs instead, by the layer's Tiling and Offset, whatever the brush size (see [Layers](layers.html#paint-layers)).

## Alpha

An alpha is a greyscale shape that shapes the dab: white paints, black does not, and grey paints part way. Its greys are the dab's whole falloff (the brush's Falloff is not applied on top), for channel and mask strokes alike.

| Setting | What it does |
|---|---|
| **Alpha** | **None** (the round dab, the default), **Library** (an alpha from Gesso's library) or **Texture** (any texture). |
| **Library Id** | With Library: a thumbnail button that opens the library. Click a thumbnail to pick it. |
| **Texture** and **Channel** | With Texture: the texture, and the channel read as the alpha (**Luminance**, **Red**, **Green**, **Blue** or **Alpha**). The texture's values are read as they are stored, without the sRGB decode. |
| **Angle** | Turns the alpha, from -180 to 180 degrees, counter-clockwise on screen. At 0 the alpha is upright in the view, as the texture looks. |
| **Follow Stroke** | Turns the alpha along the stroke's direction (from its second dab), with Angle added. |

A texture alpha can be at most 2048 x 2048. A larger one is refused with a warning naming its size, and the previous alpha comes back.

### The alpha library

The library ships with Gesso: 88 alphas for the brush, in seven groups, as in standalone texturing tools. Most are drawn by Gesso; the rest come from ambientCG, whose images are public domain (CC0). Most images are 512 x 512; the larger hard surface stamps (vents, grilles, panel seams, the hatches, panels, label plate, hinge, handle, weld bead and knurled patch) are 1024 x 1024.

| Group | Alphas |
|---|---|
| **Basic shapes** | Soft Round, Hard Round, Square, Rounded Square, Triangle, Star, Ring, Line, Shield, Seal, Heart, Hexagon, Diamond, Cross, Arrow, Chevron, Crescent, Starburst |
| **Wear** | Scratches, Scratches Heavy, Scratches Directional, Chips, Chips Small, Edge Wear, Scuffs |
| **Dirt and grime** | Grunge, Grunge Coarse, Stains, Drips, Leaks, Splatter, Spray, Dust, Leak 1 to 6, Leak Streaks 1 and 2, Rust Streak, Ring Stain 1 to 6, Smear |
| **Natural** | Cracks, Rust Spots, Lichen, Pitting |
| **Details** | Stitching |
| **Hard surface** | Rivet, Rivet Domed, Rivet Flat, Rivet Countersunk, Screw Slotted, Screw Cross, Screw Cross PZ, Screw Star, Screw Hex Socket, Hex Bolt, Bolt With Washer, Hex Nut, Washer, Vent Slots, Louvres, Round Grille, Honeycomb Vent, Perforated Hole, Panel Seam, Panel Corner Seam, Access Hatch, Access Hatch Wide, Panel Wide, Vent Wide, Label Plate, Hinge, Recessed Handle, Weld Bead, Knurled Patch, Cap |
| **Height brushes** | Wrinkles 1 to 4 |

The **Hard surface** alphas are height profiles (white is high), made for the Height channel: paint Height with a positive value to raise a rivet, a bolt head or a weld bead, with a negative value to engrave a seam, a hatch outline or vent slots. The **Height brushes** are height stamps too: paint Height with them to press wrinkles into a surface. The **Leak** and **Leak Streaks** alphas are single drips (a stain with one run of liquid from it, or a few thin runs), for a leak stamped below a rivet or a seam. The wide stamps (Access Hatch Wide, Panel Wide, Vent Wide, Label Plate) are 2:1 or 3:2 for faces a square stamp does not fit; set the brush's **Angle** to 90 for a tall one, and the Label Plate leaves room for a Text layer on top.

Rivet, Screw Slotted, Screw Cross, Hex Bolt, Vent Slots and Panel Seam used to be in Details. A brush or a fill Shape saved with one of them still finds it in Hard surface.

![The alpha picker open on the Hard surface group, beside a metal panel with rivets, an access hatch, vent slots and a weld bead stamped into its Height](images/brush-hard-surface-stamps.png)

The library also holds 28 tiling **grunges**, **surface imperfections** and **patterns** for fill layers' Shapes (see [Fill layers](fill-layers.html#shapes)). They are not offered to the brush.

The library's images are not added to your project: nothing appears in the Content Browser. Where each public-domain image comes from is listed in `Alphas/LICENCES.md` in the plugin's folder.

![The brush's alpha picker open on the Basic shapes group, its 18 thumbnails from Soft Round to Starburst, with the current alpha, Heart, highlighted, opened from the Library Id row](images/brush-alpha-picker.png)

## Turning the brush and changing Flow with Ctrl + left drag

As in standalone texturing tools, hold Ctrl and drag with the left mouse button on the painted mesh:

- **Up and down** turns the alpha, 1 degree per pixel (up is counter-clockwise on screen).
- **Left and right** changes **Flow**, 0.005 per pixel.

The drag locks to the first direction that moves 4 pixels. The outline and the preview turn live, nothing is painted, and the panel shows the new Angle and Flow. The change is one undo step ("Adjust Brush"). Ctrl + click elsewhere (on another actor or on empty space) still adds to or removes from the selection as usual.

## Painting the mask

With **Paint Mask** ticked, the brush paints the active layer's mask instead of its channels. The **Mask** section then sets:

| Setting | What it does |
|---|---|
| **Mode** | **Paint** or **Erase**. |
| **Source** | **Flat** or **Texture** (the texture's brightness is stamped). |
| **Value** | 0 hides the layer, 1 shows it. Default 0. |
| **Texture** | With a Texture source. |

Source, Value and Texture are not used in Erase mode. What black, white and Erase do to the mask is explained in [Masks and generators](masks-and-generators.html#giving-a-layer-a-mask).

## Where the paint lands

- Paint lands only on surfaces the clicked viewport can see: parts of the mesh hidden behind other parts stay unpainted. With several viewports, the camera of the viewport you click in is used.
- A click whose first hit is on another material slot paints nothing. Choose that slot in the **Slot** row to paint it.
- Where the preview shows Nanite displacement, the brush lands on the displaced surface under the cursor, so you can paint the sides and tops of raised bumps. The stroke trails the cursor very slightly there.
- Strokes cross UV seams without a visible line.

## Shortcuts

The brush keys, and how to rebind them, are in [Keyboard shortcuts](mode-and-panel.html#keyboard-shortcuts).
