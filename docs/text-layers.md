---
title: Text layers
nav_order: 9
---

# Text layers

A text layer puts text on the mesh: a serial number stamped on a plate, a label on a crate, an inscription round a ring. You place it by clicking, like a stamp, and it stays editable afterwards: change the words, the font or the spacing at any time and the text redraws in place.

## Adding and placing text

1. Click **+ Text**. A layer named "Text 1" appears on top of the stack, with **(text)** at the end of its row and the note "Click on the mesh to place the text." Nothing shows on the mesh yet.
2. Type your text in the **Text** box and press Enter.
3. Move the cursor over the mesh. The brush is now a rectangle hugging the text, with the exact text shown where a click would put it, upright as seen.
4. Adjust the stamp before you click:
   - `]` makes it wider and `[` narrower; the text's height follows.
   - Ctrl + left drag up and down turns it, 1 degree per pixel (up is counter-clockwise). Dragging sideways does nothing.
5. Click to place the text. The note goes away.

Placing is one undo step ("Place Text"). Resizing and turning the stamp before the click are not undo steps: they only shape the next stamp.

![A text layer selected and the cursor over a metal plate: the rectangle outline and the preview of the engraved text "SN 0042-17" before the click](images/text-layers-stamp-preview.png)

### Moving placed text

Select the text layer and click elsewhere on the mesh. When you select the layer, the stamp starts at the placed text's width and angle, so a click moves the text without resizing or turning it, even after you orbit the view. Each click is one undo step. Dragging between press and release does not drag the text.

A text layer has no gizmo and no Place on Surface: the stamp places it.

## Text settings

| Setting | What it does | Default |
|---|---|---|
| **Text** | The text, up to 1024 characters. Enter, or clicking away, applies it as one change; Shift+Enter starts a new line; Escape cancels the typing. | |
| **Font** | Any Font asset. Import a TTF or OTF file to make one. | Roboto |
| **Alignment** | **Left**, **Centre** or **Right**: where each line sits across the text block. | Centre |
| **Line Spacing** | The distance between lines, in line heights, from 0.5 to 3. | 1 |
| **Letter Spacing** | Space added between letters, in ems, from -0.5 to 2. | 0 |
| **Placement** | **Flat** or **Wrap** (see below). | Flat |
| **Radius** | With Wrap: how far the text sits from the axis it wraps round, in the mesh's own units. | Estimated |

Every change is one undo step. While you drag a spin box, the old text stays on screen, and the new one is drawn when you let go.

Text keeps its letter size when you edit it: longer text grows wider about its centre, and a new line makes it taller.

If the font cannot be used (it was deleted, or its Font Cache Type is Offline), the text is drawn in Roboto and a line under the layer's name in the list says why, for example "Font: it has been deleted; the text is drawn in Roboto." The real font comes back when it is restored.

## What the letters are made of

A text layer has the channels of a fill layer: switch channels on in its channel strip, and give each a flat value or a texture. A texture shows inside the letters only, repeated by **Tiling** and shifted by **Offset** inside the text's rectangle.

- For **painted lettering**, leave Base Colour on and give it a colour or a texture (gold, rust).
- For **engraved or embossed text**, switch every channel off except **Height**, and set Height below 0 to engrave or above 0 to emboss. With Tessellation on, on a Nanite mesh, the letters displace the surface; otherwise Height to Normal lights them as bumps.

You can also give a text layer a mask and paint it with **Paint Mask**, to wear part of the text away. While Paint Mask is ticked, the brush is the round mask brush instead of the text stamp.

## Flat or Wrap

- **Flat** lays the text on the surface, as a flat stamp. Choose it for plates, panels, crates and walls.
- **Wrap** bends the text round an axis, so it runs round a curved part with equal letter widths. Choose it for rings, barrels, pipes and bottles.

With Wrap:

- The outline is the rectangle bent round the part, and it follows the surface under the cursor.
- When you place it, Gesso estimates the **Radius** from the mesh under the click. Check it in the panel: a wrong Radius stretches or squashes the letters round the part, while the text's centre stays put.
- The axis lies along the view's up. Ctrl + left drag turns the axis, and so the text.
- Text longer than once round is scaled down to fit round, and never overlaps itself. The row then says "Text scaled down to fit round".

Switching a placed text between Flat and Wrap keeps it where it is. Switching to Wrap sets the Radius to an estimate from the mesh.

![The word "AURUM" wrapped round a ring with Placement set to Wrap, and the estimated Radius in the panel](images/text-layers-wrap-ring.png)

## Example: a serial number engraved on a plate

1. Click **+ Text** and type `SN 0042-17` in **Text**.
2. In the channel strip, switch every channel off except **Height**.
3. Set Height's value to -0.5.
4. On a Nanite mesh, tick **Tessellation** in the Texture set section to see the engraving displace the surface.
5. Hover over the plate, size the stamp with `]` and `[`, and click.
