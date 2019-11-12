← [[Home]]

This page helps install Stardew Valley Expanded manually. See also [[install instructions for the ModDrop mod manager|install guide (ModDrop)]]. A new save is recommended.

## Contents
* [Installing SVE](#installing-sve)
  1. [Required Mods](#required-mods)
  2. [Main Mod](#main-mod)
  * [Mac Users Warning](#mac-users-warning)
* [Optional Files](#optional-files)
  * [Immersive Farm 2 Remastered](#immersive-farm-2-remastered)
  * [Grampleton Fields](#grampleton-fields)
  * [Seasonal Touches](#seasonal-touches)
* [Prepare an Existing Save](#prepare-an-existing-save)

## Installing SVE
### Required Mods
1. Install _all_ of these mods:
   * [ ] [SMAPI](https://smapi.io/)
   * [ ] [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
   * [ ] [TMXLoader](https://www.nexusmods.com/stardewvalley/mods/1820)
   * [ ] [PyTK - Platonymous Toolkit](https://www.nexusmods.com/stardewvalley/mods/1726)
   * [ ] [Entoarox Framework](https://www.nexusmods.com/stardewvalley/mods/2269)
   * [ ] [Custom NPC Fixes](https://www.nexusmods.com/stardewvalley/mods/3849)
   * [ ] [Farm Type Manager](https://www.nexusmods.com/stardewvalley/mods/3231)
   * [ ] [Karmylla's Immersive Maps - SVE EDITION](https://www.nexusmods.com/stardewvalley/mods/1149)
   * [ ] [Winter Grass](https://www.nexusmods.com/stardewvalley/mods/1601)
   * [ ] [NPC Map Locations﻿](https://www.nexusmods.com/stardewvalley/mods/239) SVE Version.

**Your Mods folder should now look something like this, plus any additional mods you may have installed:**
<p align="center">
  <img alt="No trailing numbers, no folders in folders, and NPC Map Locations and Karmylla's are both the SVE version." src="https://camo.githubusercontent.com/964d6939589542df8e5dab78a80e38c2a250baf9/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3334303632323033323435363737373733312f3630363532373032373539313234393933302f6265666f72657376652e6a7067">
</p>

### Main Mod
1. Find [your game folder](https://stardewvalleywiki.com/Modding:Game_folder).
2. [Download this mod from Nexus](https://www.nexusmods.com/stardewvalley/mods/3753).
3. **Open the downloaded folder before moving it to Mods.** The download contains two folders: `Content` and `Mods`. Copy everything **inside** those into the equivalent ones in your game folder, overwriting any existing files.<br /><br /><sup>Tip: On MacOS, the `Content` folder is at `/Applications/Stardew Valley.app/Resources/Content` (GOG) or `~/Library/Application Support/Steam/SteamApps/common/Stardew Valley/Contents/Resources/Content` (Steam).</sup>

**After installing the main SVE mod, your Mods folder should look like this:**
<p align="center">
  <img alt="No 'Stardew Valley Expanded' folder, no 'Content' folder, no loose files laying around" src="https://cdn.discordapp.com/attachments/340622032456777731/621744181424947252/afterSVE.png">
</p>

### Mac Users Warning
**On MacOS, hold down the ```Option (or Alt) ⌥``` while merging folders.** Trying to merge without the option key will only give options for `Skip` and `Replace`. Choosing `Replace` instead of `Merge` will delete your game files and prevent your game from starting. (See [Troubleshooting](https://github.com/FlashShifter/StardewValleyExpanded/wiki/Troubleshooting#my-game-or-save-wont-load) for how to fix this!)
<p align="center">
<img alt="The location of the Option key." src="https://www.technouz.com/wp-content/uploads/2015/04/ALT-Option-Key-Mac.jpg" width="350">
</p>

## Optional Files
### Immersive Farm 2 Remastered
If you want to use Immersive Farm 2 Remastered (a new farm that replaces the standard layout):
1. Download ['Immersive Farm 2 Remastered' under Main Files](https://www.nexusmods.com/stardewvalley/mods/3753?tab=files). (Download this manually, not through a mod manager if you're using one.)
2. Drag the `[CP] Immersive Farm 2 Remastered`, `[FTM] Immersive Farm 2 Remastered` and the `[TMX] Immersive Farm 2 Remastered` folders into your Mods folder. You need **all** of these folders installed!
3. STANDARD FARM must be selected upon start of a new save file for this map to load.

### Grampleton Fields
<sup>Tip: Note that this map may cause freezing during loading or long load times for some people.  If this happens to you, try removing this pack.</sup>

If you want to install the optional large sandbox map:
1. Download ['Grampleton Fields' under Optional Files](https://www.nexusmods.com/stardewvalley/mods/3753?tab=files).
2. Drag the `[TMX] Grampleton Fields` folder into your Mods folder.

### Seasonal Touches
If you use a supported recolor:

1. Install the recolor you prefer if you haven't already. ([Unofficial Starblue Valley Update](https://stardewvalleywiki.com/Modding:Using_XNB_mods#Starblue_Valley)﻿ or [Eemie's Map Recolour For CP](https://www.nexusmods.com/stardewvalley/mods/2050))
2. Download the Recolor Compatibility Files.
3. Open the downloaded 'Recolor Compatibility Files' folder.
4. Open the folder matching your installed recolor - either 'Eemie's Recolor' or 'Starblue Valley Recolor'
5. Merge the Mods folder into your game's Mods folder.

## Prepare an existing save
If you're starting a new save (recommended), you're done! You can skip this section. ***Follow these steps if adding the mod with an existing save file.***

1. If you previously used Farm Type Manager, delete your character's data file so SVE's new forage locations are added (or manually update the data file to keep your custom forage settings).
2. Install [Instant Grow Trees﻿](https://www.nexusmods.com/stardewvalley/mods/173), play one in-game day to grow all trees added to the game, and (optionally) remove the mod. If you skip this step, it will take roughly 30 in-game days for the new trees to grow.
3. Install [Entoarox Framework](https://www.nexusmods.com/stardewvalley/mods/2269). Enter `world_bushreset` in the SMAPI console window. This will fix all of the bushes added to the game. If you skip this step, bushes will be all over the place and won't make sense.
4. You may need a no clip mod such as [Passable Objects](https://www.nexusmods.com/stardewvalley/mods/2329) to reach anything remaining that is otherwise inaccessible. 
5. Grass won't spawn the first season.

Known issue: grass will never spawn outside the farm on existing saves. There's currently no fix for this, but you can use [Time Freeze](https://www.nexusmods.com/stardewvalley/mods/973) and [CJB Item Spawner](https://www.nexusmods.com/stardewvalley/mods/93) to place grass manually. If you don't mind grass not spawning outside the farm, you can just ignore this.