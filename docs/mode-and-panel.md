---
title: The mode and its panel
nav_order: 4
---

# The mode and its panel

This chapter is a map of Gesso Painting Mode: when the brush is live, what each part of the panel does, and the keys.

## Entering and leaving the mode

All painting happens in **Gesso Painting Mode**. To enter it, click the **Gesso** button in the Level Editor's main toolbar ("Open or close Gesso Painting Mode."), or pick **Gesso Painting** from the editor's mode selector (the toolbar then reads "Gesso Painting Mode"). Click the button again, or switch to another mode, to leave.

Leaving the mode while a project has unsaved paint, or paint changed since you last applied it, opens the exit dialog (see [Saving, applying and exporting](saving-and-exporting.html#leaving-a-project-the-exit-dialog)).

## The brush is live when the layer can be painted

The **selected layer** decides whether the brush is live. There is no Paint button:

- With a **paint layer** selected, the brush paints its channels.
- With **Paint Mask** ticked, on any layer, the brush paints that layer's mask.
- With a **text layer** selected, the brush becomes a rectangular stamp that places the text.
- With a **fill** or **material layer** selected (and Paint Mask unticked), there is no brush, and the viewport works as in the Selection mode: click or marquee-drag to select actors, and move, rotate and scale them with the transform gizmo, the viewport's transform buttons or W, E and R. While a Planar or Cylindrical fill's projection gizmo shows, the actor's gizmo is hidden (see [Placing the projection](fill-layers.html#placing-the-projection)).

While the brush is live:

- Clicking a light or another non-paintable actor selects it, and painting carries on.
- Clicking another paintable mesh offers to leave the open project. The offer is the exit dialog, with a Cancel button.
- Clicking empty space keeps the project and the brush.
- The left mouse button belongs to the brush, so there is no actor gizmo and no marquee selection. W, E and R still switch the transform tool.

Gesso paints one static mesh component at a time. Instanced and spline mesh components cannot be painted, and a mesh that is still compiling must finish first. When a selection cannot be painted, Gesso says why.

## The panel, top to bottom

The mode's panel holds, from top to bottom: the layer panel, the brush settings (while the brush is live), and a folded **Settings** area. When the Mode Toolbox is narrow, the layer panel keeps its values readable and scrolls sideways instead of squeezing them.

![The whole Gesso panel with a project open on a two-slot mesh: the project buttons, the Slot row, a layer list with a fill, a paint and a material layer, the Active layer, Mask and Texture set sections, and the brush settings below](images/mode-and-panel-whole-panel.png)

### Project buttons

| Button | What it does |
|---|---|
| **New Project** | Starts a new painting project for the selected mesh. Its menu offers **One Texture Set per Material Slot** (the default) and **Whole Mesh**. |
| **Open Project** | Opens one of the mesh's projects. If the component wears a material exported from a project, that project opens at once; if the mesh has no project, a new one starts; otherwise a list lets you choose. |
| **Save Project** | Saves the project asset, with the paint as it is now. Ctrl+S does the same while a project is open. |
| **Export** | Exports each painted texture set's textures and material instance, unsaved. |

Above the buttons, the project's name. Below them, a memory warning when the layers need more GPU memory than the budget allows.

### Slot, Whole Mesh and UV Channel

The **Slot** row chooses the texture set strokes paint: one per material slot, or a single one with Whole Mesh. **Whole Mesh** and **UV Channel** can change only until the first stroke or layer change. See [Texture sets, UV channel and displacement](texture-sets.html).

### The layer list

The layers of the selected texture set, top of the stack first. Each row has an eye to show or hide the layer, its name, a mask indicator, and its kind at the end: **(paint)**, **(fill)**, **(material)** or **(text)**. Click a row to make it the active layer; double-click the name to rename it. Selecting a layer is not a change to the project: it does not mark the project unsaved. See [Layers](layers.html).

### Layer and mask buttons

**+ Paint**, **+ Fill**, **+ Text**, **Duplicate**, **Delete**, **Up**, **Down** and **+ Material**, then **+ Mask**, **- Mask** and **Paint Mask**.

### Active layer

The selected layer's settings: its opacity, its channel strip, then one row per channel it changes, and the settings of its kind (projection, tiling, text, material parameters and so on). Below it, the layer's **Mask** section when it has one.

### Texture set

Settings for the whole texture set: Height to Normal, Tessellation, the baked maps, Emissive Intensity and the backgrounds. See [Texture sets, UV channel and displacement](texture-sets.html).

### Brush settings

While the brush is live, its settings follow the layer panel: **Brush**, **Stroke**, **Alpha**, **Mask**, then one section per channel the active layer has switched on. See [The brush](brush.html).

### The Settings area

Folded at first. Click its title to open it. It holds:

| Category | Settings |
|---|---|
| **Brush Shortcuts** | **Edit Brush Shortcuts** opens the editor's Keyboard Shortcuts page, where the brush keys can be changed under Gesso. |
| **New Texture Sets** | **Resolution** (1024, 2048 or 4096; 2048 by default), the **Background** values, **Height to Normal** and its strength, and **Emissive Intensity**. These are only the values new texture sets start with: existing texture sets keep their own. |
| **Undo** | **Undo GPU Memory (MiB)** (512 by default) and **Undo System Memory (MiB)** (2048 by default). Past the GPU amount, older strokes move to system memory, where undoing them is a little slower; past the system amount, the oldest strokes can no longer be undone. They apply to projects opened after a change. |
| **Memory** | **Layer GPU Memory (MiB)** (2048 by default). Past it, the layers least recently used move to system memory and come back when needed. The active layer and the layers above it always stay on the GPU. |
| **Projects** | **Project Folder**: where new projects are created (`/Game/Gesso/Projects` by default). |
| **Export** | **Export Folder** (empty by default, so exports go beside the mesh) and an **Export** button. |

## Dialogs and pickers

Gesso's dialogs (Leave Painting Project, Open Painting Project, Add Material Layer and Missing Source Materials) open in the upper third of the editor window, centred across it. Add Material Layer and Missing Source Materials do not block the editor, so the Content Browser stays usable while they are open. While the mode starts, or a project opens or is created, a **Please wait** window shows until Gesso is ready. The colour picker and the alpha and Shape Image pickers stay inside the editor window: near its bottom or right edge they open upwards or move so that they fit. (With the panel in a floating window of its own, the alpha pickers keep to the screen instead.)

## Keyboard shortcuts

| Key | What it does |
|---|---|
| `]` and `[` | Brush larger and smaller (while the brush is live). On a text layer, the text stamp wider and narrower. |
| `}` and `{` (Shift+`]` and Shift+`[`) | Brush edge harder and softer (Falloff up and down). |
| Ctrl + left drag on the mesh | Turn the brush (drag up and down) or change its Flow (drag left and right). On a text layer, turn the stamp. |
| Ctrl + Alt + left click on the mesh | Fill the clicked face and every touching face in the same plane (see [Filling a flat face](brush.html#filling-a-flat-face)). |
| Shift + left drag on the mesh | Paint a straight line, in the direction of your first movement (see [Painting straight lines](brush.html#painting-straight-lines)). |
| Shift + left click on the mesh | Paint a straight stroke from the last stroke's end to the click (see [Joining to the last stroke](brush.html#joining-to-the-last-stroke)). |
| Shift+N | Add a fill layer (with the focus in the viewport). |
| Ctrl+S | Save the painting project (while one is open), as **Save Project** does. The level is not saved then: **Save All** (Ctrl+Shift+S) saves both. With no project open, Ctrl+S saves the level as usual. Nothing is saved in the middle of a stroke. |
| Escape | Cancel **Place on Surface**, wherever the keyboard focus is (outside a text field). |
| Ctrl+Z and Ctrl+Y | Undo and redo strokes and layer changes. |

The brush keys work with the focus in the viewport or in the panel, but not in a text field, which takes the keys itself. With no brush live, `]` and `[` change the grid snap as usual. Ctrl+S is listed as **Save Painting Project** and can be rebound in the same place. To change the keys, open the **Settings** area at the bottom of the panel and click **Edit Brush Shortcuts** under **Brush Shortcuts**: the editor's Keyboard Shortcuts page opens, and the keys are listed under **Gesso**. The size and edge hardness keys are the physical `[` and `]` keys: on a keyboard layout that types brackets with AltGr (Italian, for one), rebind them there.
