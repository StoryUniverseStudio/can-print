# Can print

Made-up drink can designs for Blender and Cycles, printed over bare metal.

This repository has materials only, with no models.

![Six drink cans in a row: cola, diet cola, orange, lemon-lime, grape and root beer](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Can print.blend` | None. It works at any distance |

## How to use it

1. Link or append the material you want:

| Material | For |
|---|---|
| **Cola can print** | The cola design |
| **Diet cola can print** | The diet cola design |
| **Orange can print** | The orange design |
| **Lemon-lime can print** | The lemon-lime design |
| **Grape can print** | The grape design |
| **Root beer can print** | The root beer design |
| **White can lettering** | The words, printed on top |
| **Dark can lettering** | Words for pale cans |

2. It is made for [Drink can](https://github.com/StoryUniverseStudio/drink-can), whose UV map is in metres, with the front of the can in the middle.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the material responds to them.

| Attribute | Shows |
|---|---|
| `wear` | Print rubbed down to the metal |
| `cavity` | Dirt in the corners |
| `grime` | Dirt that is spread out |

**To change it,** append the material and change the settings on its **Can print** node: three colours, the design, how much metal shows through, the small print and scuffs.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. No images or other people's work were used. Everything is made with Blender's own noise and patterns.

The designs were made up for this. They aren't copies of any brand. The small print and barcode are only marks, and don't say anything. The picture uses [Drink can](https://github.com/StoryUniverseStudio/drink-can) and [Aluminium](https://github.com/StoryUniverseStudio/aluminium).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
