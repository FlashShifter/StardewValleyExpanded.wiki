← [[Home]]

This page helps install Stardew Valley Expanded manually. See also [[install instructions for the ModDrop mod manager|install guide (ModDrop)]]. A new save is recommended.

Upon installing SMAPI the command console will spit out a code for for steam users to copy. Go into properties of Startdew Valley in steam and paste this code into the Launch Options box.

## Contents
* [Installing SVE](#installing-sve)
  1. [Required Mods](#required-mods)
  2. [Main Mod](#main-mod)
* [Optional Files](#optional-files)
  * [Grandpa's Farm and Immersive Farm 2 Remastered](#grandpa's-farm-and-immersive-farm-2-remastered-(IF2R))
  * [Grampleton Fields](#grampleton-fields)
  * [CJB Cheats Menu warps](#cjb-cheats-menu-warps)
* [Prepare an Existing Save](#prepare-an-existing-save)
* [Updating SVE](#updating-sve)

## Installing SVE
### Required Mods
1. Install _all_ of these mods:
   * [ ] [SMAPI](https://smapi.io/)
   * [ ] [Content Patcher](https://www.nexusmods.com/stardewvalley/mods/1915)
   * [ ] [Extra Map Layers](https://www.nexusmods.com/stardewvalley/mods/9633)
   * [ ] [Custom NPC Exclusions](https://www.nexusmods.com/stardewvalley/mods/7089)
   * [ ] [Spacecore](https://www.nexusmods.com/stardewvalley/mods/1348)
   * [ ] [Json Assets](https://www.nexusmods.com/stardewvalley/mods/1720)
   * [ ] [Expanded Preconditions Utility](https://www.nexusmods.com/stardewvalley/mods/6529)
   * [ ] [Farm Type Manager](https://www.nexusmods.com/stardewvalley/mods/3231)
   * [ ] [SAAT - Audio API And Toolkit](https://www.nexusmods.com/stardewvalley/mods/10747)
   * [ ] [Shop Tile Framework](https://www.nexusmods.com/stardewvalley/mods/5005)

**Your Mods folder (which SMAPI will create automatically) should now look something like this, plus any additional mods you may have installed. The photo below shows extra folders that are installed by SMAPI including ConsoleCommands, ErrorHandler and SaveBackup.**
<p align="center">
  <img alt="No trailing numbers and no folders in folders" src="https://i.postimg.cc/yYpFRjZs/1.png">
</p>

### Main Mod
1. Find [your game folder](https://stardewvalleywiki.com/Modding:Game_folder).  Open the Mods folder inside there.
2. [Download Stardew Valley Expanded from Nexus Mods](https://www.nexusmods.com/stardewvalley/mods/3753).
3. **Unzip the downloaded folder before moving it to Mods.** Make sure to move the unzipped folder into your mods folder. 

**After installing the main SVE mod, your Mods folder should look like this:**
<p align="center">
  <img alt="No 'Stardew Valley Expanded' folder, no 'Content' folder, no loose files laying around" src="https://i.postimg.cc/g2w3HhVR/2.png"
</p>

## Optional Files
### Grandpa's Farm and Immersive Farm 2 Remastered (IF2R)
You can change your farm layout by installing [Grandpa's Farm](https://stardew-valley-expanded.fandom.com/wiki/Grandpa%27s_Farm) or [IF2R](https://stardew-valley-expanded.fandom.com/wiki/Immersive_Farm_2_Remastered). They are new farm maps that replace the standard layout. Only one can be installed at a time, so you'll need to choose which one will compliment your play style:
1. Download `Immersive Farm 2 Remastered` or `Grandpa's Farm` under Main Files, then unzip it.
2. Drag the `Immersive Farm 2 Remastered` or `Grandpa's Farm` folder into your Mods folder.
3. STANDARD FARM must be selected upon start of a new save file for this map to load.

### Grampleton Fields
You can add a huge farmable field to the game, located east of Shearwater Bridge. View the full map [here](https://stardew-valley-expanded.fandom.com/wiki/Grampleton_Fields). Warning: It's a very large map and can cause extended loading times. A strong computer is recommended to run this map.
1. Download `Grampleton Fields` under Miscellaneous files.
2. Drag the `Grampleton Fields` folder into your Mods folder.

### CJB Cheats Menu warps
If you use [CJB Cheats Menu](https://www.nexusmods.com/stardewvalley/mods/4), you can change its warps to match SVE:

1. Download ['CJB Cheats Menu - SVE Warps' under Miscellaneous Files](https://www.nexusmods.com/stardewvalley/mods/3753?tab=files). (Download this manually, not through a mod manager if you're using one.)
2. Unzip the download.
3. Replace CJB Cheats Menu's `assets/warps.json` file with the one in the download.

## Prepare an existing save
If you're starting a new save (recommended), you're done! You can skip this section. ***Follow these steps if adding the mod with an existing save file.***

1. Install [Reset Terrain Features](https://www.nexusmods.com/stardewvalley/mods/4715). See the mod description for instructions on opening the menu.  Reset all trees and bushes using the mod. If you skip this step... bushes, trees, and debris will be all over the place and won't make sense.
2. You may need [No Clip](https://www.nexusmods.com/stardewvalley/mods/3900) to reach anything remaining that is otherwise inaccessible. 

Known issue: grass will never spawn outside the farm on existing saves. There's currently no fix for this, but you can use [Time Freeze](https://www.nexusmods.com/stardewvalley/mods/973) and [CJB Item Spawner](https://www.nexusmods.com/stardewvalley/mods/93) to place grass manually. If you don't mind grass not spawning outside the farm, you can just ignore this.

## Updating SVE
Remove all old files in your mods directory and install the new files as explained here on this page.