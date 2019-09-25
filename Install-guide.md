← [[Home]]

This page helps install Stardew Valley Expanded manually. See also [[install instructions for the ModDrop mod manager|install guide (ModDrop)]].

## Before you start
Be aware of the following:
1. **Follow the entire guide, read each step carefully, and do them in the exact order shown.** Doing the steps in the wrong order or skipping steps is the most common reason problems occur.
2. **Don't use a mod manager like Vortex.** This can't be installed the same way as most mods.
3. **Don't use any mods that edit map layouts.** Many of these will not be compatible.  For more information, see the [[Troubleshooting section|troubleshooting]].
4. **Open all unzipped folders before moving to Mods** If you unzip to a new folder instead of extracting directly, you often get a folder within a folder.  This can cause update issues.  For more information, see [this page](https://stardewvalleywiki.com/Modding:Player_Guide/Getting_Started#Install_mods).
5. **On MacOS, hold down the Option key while merging folders.** Trying to merge without the option key will only give options for Skip and Replace, which can lead to file deletion.

## Part I: install prerequisites
1. Install _all_ of these mods:
   * [ ] [SMAPI](https://smapi.io/)
   * [ ] [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
   * [ ] [TMXLoader](https://www.nexusmods.com/stardewvalley/mods/1820)
   * [ ] [PyTK - Platonymous Toolkit](https://www.nexusmods.com/stardewvalley/mods/1726)
   * [ ] [Entoarox Framework](https://www.nexusmods.com/stardewvalley/mods/2269)
   * [ ] [Custom NPC Fixes](https://www.nexusmods.com/stardewvalley/mods/3849?tab=files)
   * [ ] [Farm Type Manager](https://www.nexusmods.com/stardewvalley/mods/3231)
   * [ ] [Winter Grass](https://www.nexusmods.com/stardewvalley/mods/1601)
   * [ ] [NPC Map Locations﻿](https://www.nexusmods.com/stardewvalley/mods/239) SVE Version.

**Your Mods folder should now look something like this, plus any additional mods you may have installed:**
<p align="center">
  <img alt="No trailing numbers, no folders in folders, and NPC Map Locations is the SVE version." src="https://cdn.discordapp.com/attachments/340622032456777731/621744186630340609/beforeSVE.png">
</p>

2. Install these mods if needed:
   * [ ] [Unofficial Starblue Valley Update﻿](https://stardewvalleywiki.com/Modding:Using_XNB_mods#Starblue_Valley) (if you want to use the Starblue Valley recolor) _**OR**_
   * [ ] [Eemie's Map Recolour For CP](https://www.nexusmods.com/stardewvalley/mods/2050) (if you want to use eemie's recolor)

## Part II: install the base mod
1. Find [your game folder](https://stardewvalleywiki.com/Modding:Game_folder).
2. [Download this mod from Nexus](https://www.nexusmods.com/stardewvalley/mods/3753).
3. **Open the downloaded folder before moving it to Mods.** The download contains two folders: `Content` and `Mods`. Copy everything **inside** those into the equivalent ones in your game folder, overwriting any existing files.<br /><br /><sup>Tip: On MacOS, the `Content` folder is at `/Applications/Stardew Valley.app/Resources/Content` (GOG) or `~/Library/Application Support/Steam/SteamApps/common/Stardew Valley/Contents/Resources/Content` (Steam).</sup>

**After installing the main SVE mod, your Mods folder should look like this:**
<p align="center">
  <img alt="No 'Stardew Valley Expanded' folder, no 'Content' folder, no loose files laying around" src="https://cdn.discordapp.com/attachments/340622032456777731/621744181424947252/afterSVE.png">
</p>

## Part III: install optional files
### Immersive Farm 2 Remastered
If you want to use Immersive Farm 2 Remastered (a new farm that replaces the standard layout):
1. Download ['Immersive Farm 2 Remastered' under optional files](https://www.nexusmods.com/stardewvalley/mods/3753?tab=files).
2. Drag the `[CP] Immersive Farm 2 Remastered`, `[FTM] Stardew Valley Expanded` and the `[TMX] Immersive Farm 2 Remastered` folders into your Mods folder.
3. STANDARD FARM must be selected upon start of a new save file for this map to load.

### Starblue or Eemie's recolor
If you use (or want to use) a supported recolor:
1. Install the recolor you prefer if you haven't already. ([Unofficial Starblue Valley Update﻿](https://stardewvalleywiki.com/Modding:Using_XNB_mods#Starblue_Valley) or [Eemie's Map Recolour For CP](https://www.nexusmods.com/stardewvalley/mods/2050))
2. Download the [Recolor Compatibility Files](https://www.nexusmods.com/stardewvalley/mods/3753?tab=files).
3. Open the downloaded 'Recolor Compatibility Files' folder.
4. Open the folder matching your installed recolor - **either** 'Eemie's Recolor' or 'Starblue Valley Recolor'
5. Merge the `Mods` folder into your game's `Mods` folder.

### Grampleton Fields
<sup>Tip: Note that this map may cause freezing during loading or long load times for some people.  If this happens to you, try removing this pack.</sup>

If you want to install the optional large sandbox map:
1. Download ['Grampleton Fields' under Optional Files](https://www.nexusmods.com/stardewvalley/mods/3753?tab=files).
2. Drag the `[TMX] Grampleton Fields` folder into your Mods folder.

## Part IV: prepare existing save
If you're starting a new save, you're done! You can skip this section. ***Follow these steps if adding the mod with an existing save file.***

1. If you previously used Farm Type Manager, delete your character's data file so SVE's new forage locations are added (or manually update the data file to keep your custom forage settings).
2. Install [Instant Grow Trees﻿](https://www.nexusmods.com/stardewvalley/mods/173), play one in-game day to grow all trees added to the game, and (optionally) remove the mod. If you skip this step, it will take roughly 30 in-game days for the new trees to grow.
3. Install [Entoarox Framework](https://www.nexusmods.com/stardewvalley/mods/2269). Enter `world_bushreset` in the SMAPI console window. This will fix all of the bushes added to the game. If you skip this step, bushes will be all over the place and won't make sense.
4. Grass won't spawn the first season.

Known issue: grass will never spawn outside the farm on existing saves. There's currently no fix for this, but you can use [Time Freeze](https://www.nexusmods.com/stardewvalley/mods/973) and [CJB Item Spawner](https://www.nexusmods.com/stardewvalley/mods/93) to place grass manually. If you don't mind grass not spawning outside the farm, you can just ignore this.