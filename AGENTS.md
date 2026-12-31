# Can print: notes for AI agents

Made-up drink can designs for Blender and Cycles, printed over bare metal. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Can print.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Cola can print', 'Diet cola can print', 'Orange can print', 'Lemon-lime can print', 'Grape can print', 'Root beer can print', 'White can lettering', 'Dark can lettering']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **Cola can print**, **Diet cola can print**, **Orange can print**, **Lemon-lime can print**, **Grape can print**, **Root beer can print**, **White can lettering**, **Dark can lettering**.
- **UVs:** `UVMap`, in metres round the can and up it, as on [Drink can](https://github.com/StoryUniverseStudio/drink-can).
- **The words are separate.** The can makes them, and the lettering materials colour them.
- **No real brands.** Keep new designs made up.

## Change it

The script is `can-print/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Look at the front and back of the can.
