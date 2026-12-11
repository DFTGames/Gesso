---
title: Texture sets, UV channel and displacement
nav_order: 5
---

# Texture sets, UV channel and displacement

A texture set is the set of maps Gesso paints for one material slot. This chapter covers slots, the UV channel Gesso paints into, resolution, and Height displacement on Nanite meshes.

## Texture sets and material slots

A project holds one **texture set** per material slot of the mesh: its own layers, its own textures and its own exported material instance. Choose the texture set you paint in the **Slot** row. The layer list, the Active layer section and the Texture set section all follow the chosen set.

- A stroke paints only the chosen slot. A click whose first hit is on another slot paints nothing, and another slot in front blocks the brush.
- A slot you never paint keeps its original material, in the viewport and when you apply.
- If a material slot disappears from the mesh, its texture set is kept with its paint, marked as orphaned, and cannot be painted.

### Whole Mesh

**Whole Mesh** makes one texture set that covers every material slot, painted as one, with one material instance for all of them. Choose it with **New Project > Whole Mesh**, or tick **Whole Mesh** in the Slot row before the first stroke or layer change. After that it cannot change.

With Whole Mesh, all slots share one UV layout: where two slots' UVs overlap, both show the same paint.

## The UV channel

Gesso paints into one of the mesh's UV channels, chosen per project in the **UV Channel** row (channels 0 to 3, including lightmap channels the engine generates, listed as "1 (generated)" for example). The paint, the baked maps, the preview and the exported material all use that channel.

Painting needs UVs that do not overlap: where they overlap, paint appears in every overlapping place. Many meshes reuse UV space on channel 0 (mirrored or stacked parts), while their lightmap channel is unique. So a new project starts on the lowest channel that does not overlap, and the note under the choice explains it, for example: "Overlapping: 0%. Outside 0 to 1: 0%. Channel 1 was chosen because channel 0 overlaps." Heavy overlap shows in the warning colour.

The UV Channel can change only before the project has content: the first stroke, an added layer, or a change of the active layer locks it. Its tooltip then says why.

Painting on a lightmap channel does not stop you using ready-made maps made for channel 0: a fill layer's **Texture UVs** picks the channel its textures are sampled at (see [Fill layers](fill-layers.html#texture-uvs)).

![The Slot row with the UV Channel choice open on a mesh whose channel 0 overlaps, offering "0" and "1 (generated)", above the overlap note](images/texture-sets-uv-channel-choice.png)

## Resolution

A texture set takes its resolution when it is first painted, and keeps it. The resolution comes from **Settings > New Texture Sets > Resolution**: 1024, 2048 (the default) or 4096. To paint a texture set at another resolution, change the setting before its first stroke.

High resolutions use a lot of GPU memory. At high resolutions Gesso shows how much a paint session holds, so you can choose a lower one if the editor runs short. If the layers need more GPU memory than **Layer GPU Memory (MiB)** allows, the panel shows a warning, and the layers least recently used move to system memory (see [The mode and its panel](mode-and-panel.html#the-settings-area)).

## The Texture set section

These settings belong to the selected texture set. They are not undoable, except the Bake Settings: each change there rebakes the maps and is one undo step.

| Setting | What it does |
|---|---|
| **Height to Normal** and **Strength** | Adds the detail derived from Height to the Normal channel, in the preview and the export. Strength goes from 0 to 10. |
| **Tessellation**, **Magnitude** and **Centre** | Moves the surface by Height, on Nanite meshes (see below). |
| **Baked Maps** | The state of the texture set's baked maps, with **Bake**, **Cancel** and **Bake Settings** (see [Masks and generators](masks-and-generators.html#baked-maps)). |
| **Emissive Intensity** | How brightly the painted Emissive glows: it multiplies the Emissive colour, in the preview and in the exported material instance. The slider reaches 20; type up to 1000. |
| **Backgrounds** | What an unpainted texel (a pixel of the texture) shows, per channel. New texture sets start with mid grey Base Colour, Roughness 0.5, Metallic 0, Height 0, Ambient Occlusion 1 and black Emissive. |

New texture sets take these values from **Settings > New Texture Sets**. Changing the settings there leaves existing texture sets as they are.

## Nanite displacement

On a **Nanite** mesh, the Height channel can move the surface, live while you paint and in the exported material.

1. Switch **Height** on in a layer's channel strip and paint it, or fill it from a height map.
2. In the Texture set section, tick **Tessellation**.
3. Set **Magnitude**: how far Height moves the surface. Height 1 and -1 move it by half the Magnitude, up and down. A new texture set starts at 5% of the mesh's size.
4. Set **Centre** if needed: the Height value, mapped to 0 to 1, that leaves the surface in place. The default 0.5 means Height 0 stays put.

The displacement shows whenever Tessellation is ticked, while you paint too. The brush lands on the displaced surface under the cursor, so you can paint the sides and tops of the bumps you raise. Dragging Magnitude updates the surface when you release the slider.

When you apply or export, the material instance carries Tessellation with the same Magnitude and Centre, and displaces as the preview did.

![A raised Height stroke displacing a Nanite cube with Tessellation on, and the Texture set section showing Tessellation, Magnitude and Centre](images/texture-sets-tessellation.png)

### When the surface does not move

A note under the Tessellation settings explains why, in the warning colour:

- "The mesh is not Nanite: Tessellation moves Nanite meshes only."
- "Nanite tessellation is turned off for this project or scalability level", with the console variables that are at 0 in brackets (`r.Nanite.Tessellation`, `r.Nanite.ProgrammableRaster` or `r.Nanite.ComputeRasterization`). All three must be on.
- The component draws without Nanite (Disallow Nanite or Force Disable Nanite). The preview still displaces, but the applied material will not displace on that component.

On a mesh with hard edges or UV seams, the faces move apart along them, leaving cracks. This is how displacement works on split vertices, not a fault of the paint.
