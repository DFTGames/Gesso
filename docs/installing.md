---
title: Installing and requirements
nav_order: 2
---

# Installing and requirements

## Requirements

- **Unreal Engine 5.9 or 5.8** on **Windows 64-bit**. Gesso is developed and tested mainly on 5.9; the 5.8 version is built from the same code and has every feature.
- A desktop GPU with DirectX 12. Gesso paints on the GPU, and high resolutions use a lot of video memory: a 4096 texture set needs far more than a 2048 one.
- Gesso is tested in projects that use Substrate, DirectX 12 and Shader Model 6. It also starts in a new project with the engine's default targets (Shader Model 5 and 6).
- For live displacement from the Height channel: a Nanite mesh, and Nanite tessellation turned on in the project (`r.Nanite.Tessellation 1`). Everything else works on any static mesh. See [Texture sets, UV channel and displacement](texture-sets.html#nanite-displacement).

Gesso needs the engine's **Geometry Processing** plugin. It is part of the engine, and Gesso enables it automatically, so there is nothing to do.

## Installing from Fab

Gesso is distributed on Fab and installed into the engine from the Epic Games Launcher, like other Fab code plugins. Once installed, it can be enabled in any project on that engine version.

1. Add Gesso to your library on Fab, on the Fab website or in the launcher's Fab tab.
2. Close the Unreal Editor. In the Epic Games Launcher, open the **Library** tab. Under **Fab Library**, find Gesso and choose **Install to Engine**, then pick your engine version (5.9 or 5.8).
3. Open your project and go to **Edit > Plugins**. Find **Gesso** (category Editor), tick **Enabled** if it is not already ticked, and restart the editor when asked.

Enable it in each project you want to paint in.

## Installing from a ZIP

If you downloaded Gesso as a ZIP, install it in one project as a project plugin. Each engine version has its own ZIP (for example `Gesso-1.0.1-UE5.9-Win64.zip`): use the one for your engine.

1. Close the Unreal Editor.
2. Copy the `Gesso` folder from the ZIP into a `Plugins` folder beside your project's `.uproject` file (create the folder if there is none), so that you have `Plugins/Gesso/Gesso.uplugin`.
3. Open the project and enable Gesso in **Edit > Plugins**, as above.

If the editor says the Gesso modules are missing or were built with a different engine version, you have the ZIP for another version.

## After installing

When Gesso is loaded, a **Gesso** button appears in the Level Editor's main toolbar.

![The Level Editor's main toolbar with the Gesso button highlighted and its tool tip, "Open or close Gesso Painting Mode."](images/installing-toolbar-gesso-button.png)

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

Exported textures and material instances are ordinary assets that do not need the plugin. To stop using Gesso in a project, untick it in **Edit > Plugins** and restart the editor. To remove it from the engine, open the launcher's **Library** tab and remove Gesso from the plugins installed on that engine version (a ZIP install is removed by deleting `Plugins/Gesso` with the editor closed). Keep `/Game/Gesso/M_Gesso_OutputORM` and `/Game/Gesso/Textures` if you use exported materials. Your painting projects can only be opened again with Gesso installed.
