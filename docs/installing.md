---
title: Installing and requirements
nav_order: 2
---

# Installing and requirements

## Requirements

- **Unreal Engine 5.9** on **Windows 64-bit**. Gesso 0.1 is built and tested for this version only.
- A desktop GPU with DirectX 12. Gesso paints on the GPU, and high resolutions use a lot of video memory: a 4096 texture set needs far more than a 2048 one.
- Gesso is tested in projects that use Substrate, DirectX 12 and Shader Model 6. It also starts in a new project with the engine's default targets (Shader Model 5 and 6).
- For live displacement from the Height channel: a Nanite mesh, and Nanite tessellation turned on in the project (`r.Nanite.Tessellation 1`). Everything else works on any static mesh. See [Texture sets, UV channel and displacement](texture-sets.html#nanite-displacement).

Gesso needs the engine's **Geometry Processing** plugin. It is part of the engine, and Gesso enables it automatically, so there is nothing to do.

## Installing in a project

Gesso is installed as a project plugin.

1. Close the Unreal Editor.
2. In your project's folder (the one holding the `.uproject` file), create a `Plugins` folder if there is none.
3. Unzip the Gesso package into `Plugins`, so that you have `Plugins/Gesso/Gesso.uplugin`.
4. Open the project. If the editor asks to build or enable the plugin, accept.
5. Open **Edit > Plugins** and check that **Gesso** (category Editor) is enabled. It is marked as experimental.

When Gesso is loaded, a **Gesso** button appears in the Level Editor's main toolbar.

> **Screenshot to add:** the Level Editor's main toolbar with the Gesso button highlighted.

## What Gesso adds to your project

Gesso creates a few assets in your project as you use it, all under `/Game/Gesso` unless you choose other folders:

| Folder or asset | What it is |
|---|---|
| `/Game/Gesso/Projects` | Your painting projects (the default folder; you can change it). |
| `/Game/Gesso/M_Gesso_OutputORM` and `/Game/Gesso/Textures` | The parent material of every exported material instance, and its two default textures. Built the first time you export. |
| `/Game/Gesso/Functions` | Material functions that let your own materials read the baked maps. Built the first time you enter Gesso Painting Mode. |

Exported textures and material instances go beside the painted mesh by default, in a `Materials` folder. See [Saving, applying and exporting](saving-and-exporting.html).

Keep `/Game/Gesso/M_Gesso_OutputORM` and its textures: every exported material instance uses them, and they ship with your game like any other asset.

## Removing Gesso

Exported textures and material instances are ordinary assets that do not need the plugin. To remove Gesso, close the editor and delete `Plugins/Gesso`. Keep `/Game/Gesso/M_Gesso_OutputORM` and `/Game/Gesso/Textures` if you use exported materials. Your painting projects can only be opened again with Gesso installed.
