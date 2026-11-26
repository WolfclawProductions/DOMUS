# DOMUS — Digital Open Modular Urban System

DOMUS is a Blender kit of modular Roman architecture: hand-made walls, doors, windows, arches, columns, mouldings, roofs and props, plus procedural generators that build Roman buildings, temples, houses and whole street grids from those pieces.

**Version:** 0.4.0 · **Requires:** Blender 5.2

## What's in 0.4.0

- 18 procedural generators: Column Builder, Moulding Runner, Arcade, Building Generator (with curved versions), Stairs, Dome, Conical Roof Tiles, Roof Struts, Theatre, Temple, Round Temple, Floor-Plan House, Street Grid, Lararium and Arch.
- Retopologized photogrammetry: a fountain, an ornate entablature and a decorative trim set.
- The old column building method is deprecated: build columns with the Column Builder.
- The DOMUS Texture Pack 0.1.0 is a separate download, with textures derived from real Roman archaeology.

## Getting started

1. Open `DOMUS_Pack_0.4.0.blend` in Blender 5.2.
2. Each generator has a demo object in the **Generators** collection. Select one and open the Modifier tab to change its settings.
3. To use a generator in your own file, use **File ▸ Append** and append its demo object.
4. Check the Wiki for user guides and tutorials.

## Working with this repository

The `.blend` and image files are stored with [Git LFS](https://git-lfs.com). Install Git LFS once (`git lfs install`) before cloning, or you will only get small pointer files instead of the real files.

```
git clone <repository URL>
```

The Blender files are marked lockable, because they can't be merged. Lock a file before editing it and unlock it when you push:

```
git lfs lock DOMUS_Pack_0.4.0.blend
git lfs unlock DOMUS_Pack_0.4.0.blend
```
