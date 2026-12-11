---
title: Saving, applying and exporting
nav_order: 11
---

# Saving, applying and exporting

Gesso keeps your work in a **project**, and turns it into ordinary assets in two ways: **Export** writes textures and a material instance, and applying (when you leave a project) exports, saves and puts the material on the mesh. There is no Apply button: you apply by choosing **To this instance only** or **To the mesh** in the Leave Painting Project dialog.

## Projects

A project holds everything you paint on one mesh: its texture sets, layers, masks and settings. It is an asset in your Content Browser, named after the mesh (`GessoP_<Mesh>`, then `GessoP_<Mesh>_2` and so on), created in the **Project Folder** (`/Game/Gesso/Projects` by default; change it in the panel's **Settings** area).

- **New Project** creates a project. It stays in memory until you save it.
- **Save Project** saves it, with the paint as it is now. While a project is open in the mode, **Ctrl+S** saves the project too (not the level); **Save All** saves both.
- Selecting a layer or a texture set does not count as a change, so it does not mark a saved project unsaved.
- You can rename or move a saved project in the Content Browser; Gesso still finds it.
- An exported material is linked only to the project that made it: a new project that takes the name of a deleted one does not adopt the deleted project's exports.

A project belongs to a **mesh**, not to one actor. Every actor that uses the mesh can open it, and shows the same paint while it is open.

### Opening a project

Select the mesh and click **Open Project**:

- If the component wears a material exported from a project, that project opens at once.
- If the mesh has no project, a new one is started.
- Otherwise the **Open Painting Project** window lists the mesh's projects with their last save time ("Not saved yet" for an unsaved one), and **New Project** last. Choose one and click **Open** (or **Create** for New Project, with the **Whole Mesh** option). **Cancel** opens nothing.

With a project already open, Open Project always shows the list, so you can switch to another project of the mesh.

![The Open Painting Project window listing two projects of one mesh with their last save times, and New Project last](images/saving-and-exporting-open-project.png)

### Different paint on two copies of one mesh

Since a project belongs to the mesh, two actors of one mesh need two projects to look different:

1. Paint the first actor, leave the project and apply **To this instance only**.
2. Select the second actor, click **New Project** (or Open Project, then New Project in the list), paint, leave and apply **To this instance only**.

Each actor then wears its own material instance, and the mesh asset is unchanged. Open Project on either actor opens its own project directly.

## Leaving a project: the exit dialog

When you leave a project that has unsaved paint, or paint changed since you last applied it, the **Leave Painting Project** dialog opens. You leave a project by leaving Gesso Painting Mode, by clicking another paintable mesh, or by opening another project.

| Choice | What it does |
|---|---|
| **To this instance only** | Sets the painted material on this component only, as an override per painted slot. The level changes; the mesh asset does not. |
| **To the mesh (every instance that does not override it)** | Sets the painted material in the mesh asset's slots, so every actor of the mesh without its own override shows it. |
| **Don't apply** | Leaves without applying. |
| **Save Project** | Saves the project. Always ticked when you apply, since every apply saves the project. Choosing Don't apply on a project that has never been saved unticks it, unless you have ticked it yourself in this dialog. Unticked with Don't apply, a saved project keeps its changes in memory, unsaved. A new project is thrown away ("The painting will be discarded."). |

The dialog starts on the project's last choice (To this instance only for a new project). Click **Leave** (or press Enter) to go, or **Cancel** (or press Escape) to stay. When you leave by switching modes, there is no Cancel: closing the dialog with its X, or pressing Escape, keeps the project as it is, without applying or saving.

![The Leave Painting Project dialog with To this instance only selected and Save Project ticked and greyed](images/saving-and-exporting-leave-dialog.png)

An apply exports and saves the textures and the material instance, saves the project, and assigns the material. One Ctrl+Z after leaving removes the assignment (the exported assets and the project stay).

A new project you leave without changing anything asks nothing and leaves the mesh's materials alone.

### When an option is refused

An option that cannot work is greyed, with its reason:

- **To this instance only** is refused when the actor's construction script creates the component, or sets its materials, on every run (the material would not be kept), and for components inside a packed level actor or a level instance you are not editing.
- **To the mesh** is refused for engine content, which other projects share. Work on a copy of the mesh in your project.

The dialog also tells you when the component overrides a painted slot itself, so that an apply to the mesh would not show there.

## Export

**Export** in the panel writes each painted texture set's textures and material instance, and leaves them **unsaved**, so you can check them first. A notice names the folders: "Save them to keep them." Export again to update the same assets.

Use Export to look at the textures or to try the material elsewhere while you work. Apply when you leave the project, once you are done.

If material layers are still rendering or maps still baking, Export waits behind a progress window; **Cancel** writes nothing. Export is refused, with the reason, while a material layer is missing, in error or refused, or a bake has failed: fix the problem, or hide the layer that needs it.

### Where the files go

By default, exports go **beside the painted mesh**:

- the material instance in a `Materials` folder next to the mesh;
- the textures in `Materials/Textures`.

The folders are created when missing. A mesh outside a writable content folder (an engine mesh, say) exports to `/Game/Gesso/Materials` instead. To send everything to one folder of your choice, set **Export Folder** in the panel's **Settings** area. While it is empty, a project that has exported before keeps updating its own assets where they are.

### What is exported

For each painted texture set:

| Asset | Contents |
|---|---|
| `T_<Project>_<Slot>_BaseColour` | Base Colour, an sRGB colour texture. |
| `T_<Project>_<Slot>_Normal` | Normal, a normal map. With Height to Normal on, it includes the detail derived from Height. |
| `T_<Project>_<Slot>_ORM` | Packed masks: Ambient Occlusion in red, Roughness in green, Metallic in blue. |
| `T_<Project>_<Slot>_Emissive` | Emissive, an sRGB colour texture. |
| `T_<Project>_<Slot>_Height` | Height, a 16-bit floating-point texture. |
| `MI_<Project>_<Slot>` | The material instance that uses them. |

A Whole Mesh project leaves out `_<Slot>`. When a name is taken by another project's assets, Gesso adds `_2`, `_3` and so on.

The material instance's parent is `/Game/Gesso/M_Gesso_OutputORM`, which Gesso creates in your project at the first export. The instance carries the texture set's Emissive Intensity, its Tessellation settings and the painted UV channel. It is an ordinary material instance: you can edit it. The exported textures and the material are ordinary project assets, and the material does not need Gesso at runtime.

## Things to know

- **Closing the editor with a project open** skips the exit dialog. The editor's own save prompt offers the project; answering Don't Save keeps it as last saved.
- **If the painted mesh is rebuilt** while a project is open (for example by changing its Nanite settings), painting ends with a notice such as "SM_Crate was rebuilt. Painting ended; the paint is in GessoP_SM_Crate, not yet saved." Click Open Project to carry on.
- **If the mesh changed since the project was saved**, the project opens with a warning, and the paint may not line up.
- **A project saved by this version of Gesso** cannot be opened by an older Gesso build, which refuses it as made by a newer Gesso.
- **The library's alphas and grunges**, and the baked maps, are not stored in your project or your exports' dependencies: the exported textures already hold their effect.
