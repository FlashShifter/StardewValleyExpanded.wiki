← [[Home]]

This page helps install Stardew Valley Expanded manually. See also [[install instructions for the ModDrop mod manager|install guide (ModDrop)]].

## Before you start
Be aware of the following:
1. **Follow the entire guide, read each step carefully, and do them in the exact order shown.** Doing the steps in the wrong order or skipping steps is the most common reason problems occur.
2. **Don't use a mod manager like Vortex.** This can't be installed the same way as most mods.
3. **Don't use any mods that edit map layouts.** These are not compatible with SVE.
4. **On MacOS, hold down the Option key while merging folders.** Trying to merge without the option key will only give options for Skip and Replace, which can lead to file deletion.

## Part I: install prerequisites
1. Install _all_ of these mods:
   * [ ] [SMAPI](https://smapi.io/)
   * [ ] [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
   * [ ] [Entoarox Framework](https://www.nexusmods.com/stardewvalley/mods/2269)
   * [ ] [Advanced Location Loader](https://www.nexusmods.com/stardewvalley/mods/2270)
   * [ ] [Karmylla's Immersive Map Edits﻿](https://www.nexusmods.com/stardewvalley/mods/1149)
   * [ ] [Summit Reborn﻿](https://www.nexusmods.com/stardewvalley/mods/2073)
   * [ ] [Farm Type Manager](https://www.nexusmods.com/stardewvalley/mods/3231)
   * [ ] [Winter Grass](https://www.nexusmods.com/stardewvalley/mods/1601)
2. Install these mods if needed:
   * [ ] [NPC Map Locations﻿](https://www.nexusmods.com/stardewvalley/mods/239) (if you want the Remastered Immersive Farm 2 map)
   * [ ] [Unofficial Starblue Valley Update﻿](https://stardewvalleywiki.com/Modding:Using_XNB_mods#Starblue_Valley) (if you want to use the Starblue Valley recolor)

## Part II: install the base mod
1. Find [your game folder](https://stardewvalleywiki.com/Modding:Game_folder).
2. [Download this mod from Nexus](https://www.nexusmods.com/stardewvalley/mods/3753).
3. The download contains two folders: `Content` and `Mods`. Copy everything **inside** those into the equivalent ones in your game folder, overwriting any existing files.<br /><br /><sup>Tip: On MacOS, the `Content` folder is at `/Applications/Stardew Valley.app/Resources/Content` (GOG) or `~/Library/Application Support/Steam/SteamApps/common/Stardew Valley/Contents/Resources/Content` (Steam).</sup>

## Part III: install compatibility files
### Immersive Farm 2
If you want to use Immersive Farm 2 (a new farm layout):
1. Download ['Immersive Farm 2 Remastered' under optional files](https://www.nexusmods.com/stardewvalley/mods/3753?tab=files).
2. Merge the download's `Mods` folder into your game's `Mods` folder.

This will replace some files in SVE (primarily overriding the forest warp so it works with the farm).

NOTE: the download has a folder named `Fixed Greenhouse Tilesheets`. When you repair your Greenhouse in-game, drag and drop these files into the Immersive Farm 2 assets folder. It will override the four custom sprite sheets, changing the broken Greenhouse to the fixed version. See [[troubleshooting]] for more info.


### Starblue Valley recolor
If you use (or want to use) the Starblue Valley recolor:
1. Install the [Unofficial Starblue Valley Update﻿](https://stardewvalleywiki.com/Modding:Using_XNB_mods#Starblue_Valley) if haven't already.
2. Download the [Starblue Valley Compatibility Files](https://www.nexusmods.com/stardewvalley/mods/3753?tab=files).
3. Open the download's `Open Me` folder.
4. Merge the `Mods` folder into your game's `Mods` folder.
5. If you're using Immersive Farm 2 Remastered, YOU MUST open the Immersive Farm folder and take either the broken Greenhouse or fixed Greenhouse tilesheets. Place these within the `assets` folder of your Immersive Farm 2 Remastered folder.

## Part IV: prepare existing save
If you're starting a new save, you're done! You can skip this section. ***Follow these steps if adding the mod with an existing save file.***

1. If you previously used Farm Type Manager, delete your character's data file so SVE's new forage locations are added (or manually update the data file to keep your custom forage settings).
2. Install [Instant Grow Trees﻿](https://www.nexusmods.com/stardewvalley/mods/173), play one in-game day to grow all trees added to the game, and (optionally) remove the mod. If you skip this step, it will take roughly 30 in-game days for the new trees to grow.
3. Enter `world_bushreset` in the SMAPI console window. This will fix all of the bushes added to the game. If you skip this step, bushes will be all over the place and won't make sense.
4. Grass won't spawn the first season.

Known issue: grass will never spawn outside the farm on existing saves. There's currently no fix for this, but you can use [Time Freeze](https://www.nexusmods.com/stardewvalley/mods/973) and [CJB Item Spawner](https://www.nexusmods.com/stardewvalley/mods/93) to place grass manually. If you don't mind grass not spawning outside the farm, you can just ignore this.