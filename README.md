# Gesso

Gesso is an Unreal Engine editor plugin for painting layered PBR textures directly on meshes in the level viewport. It exports ordinary textures and a material instance into your project, so nothing at runtime depends on the plugin.

This repository holds Gesso's public roadmap, bug reports and discussions. It does not hold the plugin's source code.

## Status

Gesso 1.0 is the first release, for **Unreal Engine 5.9 and 5.8 on Windows 64-bit**. Please tell us about anything that goes wrong.

What it does today:

- Paint, fill, material and text layers, each with its own mask, blend modes and opacity, over seven channels (Base Colour, Normal, Roughness, Metallic, Height, Ambient Occlusion, Emissive).
- A brush with alphas from a built-in library, any texture as an alpha or stamp, and an exact preview of the next dab before you click.
- Fill layers with texture tiling, texture bombing to hide repeats, Planar and Cylindrical projection, and Shapes from a library of tiling grunges and patterns.
- Text placed on the mesh by clicking, flat or wrapped round a curved surface, and editable afterwards.
- Baked Ambient Occlusion, Curvature, Edges and Thickness, driving generator masks such as edge wear and cavity dirt.
- Live Nanite displacement from the Height channel while you paint.
- Export to standard textures and a material instance beside the painted mesh.

## Manual

The [Gesso manual](https://dftgames.github.io/Gesso/) covers installing, a first project from start to export, and every tool.

## Roadmap

The roadmap lives on the [Gesso roadmap board](https://github.com/orgs/DFTGames/projects/3/views/2), in four columns: **Now**, **Next**, **Later** and **Done**.

### Engines

Gesso is made for Unreal Engine today, with versions for Unity and Godot planned. Each roadmap item is tagged with the versions it is for:

- `Unreal Engine`, `Unity`, `Godot`: planned for that version, or, on a done item, shipped in it. Everything done so far is in the Unreal Engine version.
- `Shared`: a planned feature meant for every version of Gesso. Done items carry only the engine they shipped in.

The board has a view per engine, each also showing the planned shared items: [Unreal Engine](https://github.com/orgs/DFTGames/projects/3/views/3), [Unity](https://github.com/orgs/DFTGames/projects/3/views/4) and [Godot](https://github.com/orgs/DFTGames/projects/3/views/5).

### Vote on what comes next

Every roadmap item is an issue with the `roadmap` label. **Vote by adding a 👍 reaction to the issue.** Please do not post "+1" comments; reactions are what we count.

- [Most wanted roadmap items](https://github.com/DFTGames/Gesso/issues?q=is%3Aissue+is%3Aopen+label%3Aroadmap+sort%3Areactions-%2B1-desc), sorted by votes.
- Comments on a roadmap issue are welcome when they add something: how you would use the feature, or what would make it work for you.

### Suggest a feature

Post new ideas in [Discussions, under Ideas](https://github.com/DFTGames/Gesso/discussions/categories/ideas), where others can upvote them. Popular ideas that fit Gesso are moved onto the roadmap.

## Report a bug

[Open a bug report](https://github.com/DFTGames/Gesso/issues/new/choose) and fill in the form. The most useful reports name the Gesso version (shown in Edit > Plugins), the Unreal Engine version, and the steps that lead to the problem, with a screenshot or the editor log where it helps.

## Questions

Ask in [Discussions, under Q&A](https://github.com/DFTGames/Gesso/discussions/categories/q-a).

---

Gesso is made by DFT Games Studios.
