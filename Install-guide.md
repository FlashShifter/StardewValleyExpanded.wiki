← [[Home]]

This page helps install Stardew Valley Expanded manually. See also [[install instructions for the ModDrop mod manager|install guide (ModDrop)]]. A new save is recommended.

## Contents
* [Installing SVE](#installing-sve)
  1. [Required Mods](#required-mods)
  2. [Main Mod](#main-mod)
* [Optional Files](#optional-files)
  * [Immersive Farm 2 Remastered](#immersive-farm-2-remastered)
  * [CJB Cheats Menu warps](#cjb-cheats-menu-warps)
* [Prepare an Existing Save](#prepare-an-existing-save)
* [Updating SVE](#updating-sve)

## Installing SVE
### Required Mods
1. Install _all_ of these mods:
   * [ ] [SMAPI](https://smapi.io/)
   * [ ] [Content Patcher](https://www.moddrop.com/stardew-valley/mods/470174-content-patcher)
   * [ ] [TMXLoader](https://www.moddrop.com/stardew-valley/mods/771913-tmxl-map-toolkit)
   * [ ] [PyTK - Platonymous Toolkit](https://www.moddrop.com/stardew-valley/mods/793815-pytk-platonymous-toolkit)
   * [ ] [Spacecore](https://www.moddrop.com/stardew-valley/mods/136998-spacecore)
   * [ ] [Json Assets](https://www.moddrop.com/stardew-valley/mods/399895-json-assets)
   * [ ] [Farm Type Manager](https://www.moddrop.com/stardew-valley/mods/598755-farm-type-manager-ftm)
   * [ ] [Winter Grass](https://www.moddrop.com/stardew-valley/mods/833542-winter-grass)

**Your Mods folder should now look something like this, plus any additional mods you may have installed.**
<p align="center">
  <img alt="No trailing numbers, no folders in folders, and NPC Map Locations and Karmylla's are both the SVE version." src="https://cdn.discordapp.com/attachments/340622032456777731/660999056767844374/1229beforesve.jpg">
</p>

### Main Mod
1. Find [your game folder](https://stardewvalleywiki.com/Modding:Game_folder).  Open the Mods folder inside there.
2. [Download this mod from ModDrop](https://www.moddrop.com/stardew-valley/mods/833179-stardew-valley-expanded).
3. **Open the downloaded folder before moving it to Mods.** The download contains many folders. Copy **all** of those folders into your Mods folder.

**After installing the main SVE mod, your Mods folder should look like this:**
<p align="center">
  <img alt="No 'Stardew Valley Expanded' folder, no 'Content' folder, no loose files laying around" src="https://i.imgur.com/YOfaDPo.png" width="315px">
</p>

## Optional Files
### Immersive Farm 2 Remastered
If you want to use Immersive Farm 2 Remastered (a new farm that replaces the standard layout):
1. Download ['Immersive Farm 2 Remastered' under Main Files](https://www.moddrop.com/stardew-valley/mods/833727-immersive-farm-2-remastered). (Download this manually, not through a mod manager if you're using one.)
2. Drag the `[CP] Immersive Farm 2 Remastered`, `[FTM] Immersive Farm 2 Remastered` and the `[TMX] Immersive Farm 2 Remastered` folders into your Mods folder. You need **all** of these folders installed!
3. STANDARD FARM must be selected upon start of a new save file for this map to load.

**After installing Immersive Farm 2 Remastered, your Mods folder should look like this:**
<p align="center">
<img alt="No 'Stardew Valley Expanded' folder, no 'Content' folder, no loose files laying around" src="https://i.imgur.com/dhD4x2z.png" width="315px">

### CJB Cheats Menu warps
If you use [CJB Cheats Menu](https://www.moddrop.com/stardew-valley/mods/741872-cjb-cheats-menu), you can change its warps to match SVE:

1. Download ['CJB Cheats Menu - SVE Warps' under Miscellaneous Files](https://www.nexusmods.com/stardewvalley/mods/3753?tab=files). (Download this manually, not through a mod manager if you're using one.)
2. Unzip the download.
3. Replace CJB Cheats Menu's `assets/warps.json` file with the one in the download.

## Prepare an existing save
If you're starting a new save (recommended), you're done! You can skip this section. ***Follow these steps if adding the mod with an existing save file.***

1. Install [Reset Terrain Features](https://www.nexusmods.com/stardewvalley/mods/4715). See the mod description for instructions on opening the menu.  Reset all trees and bushes using the mod. If you skip this step, bushes will be all over the place and won't make sense.
2. You may need a no clip mod such as [Passable Objects](https://www.nexusmods.com/stardewvalley/mods/2329) to reach anything remaining that is otherwise inaccessible. 

Known issue: grass will never spawn outside the farm on existing saves. There's currently no fix for this, but you can use [Time Freeze](https://www.nexusmods.com/stardewvalley/mods/973) and [CJB Item Spawner](https://www.nexusmods.com/stardewvalley/mods/93) to place grass manually. If you don't mind grass not spawning outside the farm, you can just ignore this.

## Updating SVE
If updating to 1.10+, please remove all previous SVE files and follow the updated install guide.  Many files were changed and a new cleaner structure was introduced.