← [[Home]]

This page helps with common issues. See [[Home]] for the install guide, FAQs, etc.

## Contents
* [Basics](#basics)
  * [Known bugs](#known-bugs)
  * [Incompatible mods](#incompatible-mods)
  * [Recheck install instructions](#recheck-install-instructions)
* [Common issues](#common-issues)
  * [No trees/grass, or bushes are glitched](#no-treesgrass-or-bushes-are-glitched)
  * [Conflict with another mod that changes maps](#conflict-with-another-mod-that-changes-maps)
  * [Forest map not loading, SMAPI says it's loaded twice](#forest-map-not-loading-smapi-says-its-loaded-twice)
  * [Warping from forest to immersive farm drops you in the lake](#warping-from-forest-to-immersive-farm-drops-you-in-the-lake)
  * [Warping from bus stop to immersive farm is glitched](#Warping-from-bus-stop-to-immersive-farm-is-glitched)
  * [Town has pink flowers instead of buildings/crops](#town-has-pink-flowers-instead-of-buildingscrops)
  * [Grass around dog house on the Immersive Farm map is a different color](#grass-around-dog-house-on-the-immersive-farm-map-is-a-different-color)
  * [Custom greenhouse building not showing up / can enter broken greenhouse](#custom-greenhouse-building-not-showing-up--can-enter-broken-greenhouse)
  * [Advanced Location Loader crashes](#advanced-location-loader-crashes)
  * [My mini map is the same](#my-mini-map-is-the-same)
  * [Multiplayer will not let other players join](#multiplayer-will-not-let-other-players-join)
* [Ask for help](#ask-for-help)

## Basics
### Known bugs
* Advanced Location Loader (ALL) may rarely and randomly crash with a _failed in the GameLoop.DayStarted event_ or _object reference can't be found_ error. This is a bug fixed in the upcoming Advanced Location Loader 2.0. For now you can just restart your game to fix it.
* Advanced Location Loader instantly respawns debris and trees on custom maps after you close the game. This is a bug fixed in the upcoming Advanced Location Loader 2.0. Until that's fixed, the extra crop field in the Town East map is closed off.
* When added to an existing save, grass won't spawn outside the farm. Unfortunately there's no current fix, beyond planting grass yourself.

### Incompatible mods
**Any mods that patch these maps are incompatible:**

* _Exterior Maps_: Town, Forest, Backwoods, Beach, Mountain, Railroad, Summit, Desert, Skull Cavern, and any festival maps. If you use Immersive Farm 2 Remastered, that list also includes Bus Stop, Greenhouse and Farm Cave.

* _Interior Building Maps_: AdventureGuild, AnimalShop, ArchaeologyHouse, Blacksmith, Club, ElliottHouse, FishShop, HaleyHouse, HarveyRoom, Hospital, JoshHouse, LeahHouse, ManorHouse, Saloon, SamHouse, SandyHouse, ScienceHouse, SebastianRoom, SeedShop, Trailer, Trailer_big, WitchHut, WizardHouse and WizardHouseBasement.

**Note**: These interior maps are handled by the required mod Karmylla's Immersive Maps - SVE edition.  Any compatibility patches for the original edition of Karmylla's maps are **NOT** compatible with SVE.

### Recheck install instructions
If something went wrong, _make sure you follow the [[install guide]] exactly._ This mod is complex and needs to be installed in a very specific way.

## Common issues
### No trees/grass, or bushes are glitched
That happens with pre-existing saves. You need to download [Instant Grow Trees](https://www.nexusmods.com/stardewvalley/mods/173), play for one day, then enter <code>world_bushreset</code> into the SMAPI window to fix it. Unfortunately, nothing can be done about the grass not spawning except manually planting the grass yourself.
 
### Conflict with another mod that changes maps
Each map can only be replaced once, and SVE replaces nearly every map in the game. See the included Installation Guide for how to enable compatibility with supported mods.

(Note: replacing the SVE map files directly is not recommended, since that will break many SVE events that expect the SVE map layouts.)

### Forest map not loading, SMAPI says it's loaded twice
You need to download SVE first, ''then'' Immersive Farm 2 Remastered. The new farm map also loads the forest map into the game, except with changed warp locations. The SVE content file present in the Immersive Farm 2 Remastered folder needs to override the content file present in the [CP] Stardew Valley Expanded folder.

### Warping from forest to immersive farm drops you in the lake
You need to download Immersive Farm 2 Remastered again. The forest map needs to be replaced.

### Warping from bus stop to immersive farm is glitched
Immersive Farm 2 Remastered is only compatible with the standard farm.  Either start a new save file or [edit your save file](https://stardewvalleywiki.com/Saves#Edit_a_save).  If you are unsure of how to do this, please ask for help.

### Town has pink flowers instead of buildings/crops
Karmylla's mod is required mod for the Pelican Town map and respective festivals (see requirements). Make sure you install her mod, then re-install SVE.

### Grass around dog house on the Immersive Farm map is a different color
Make sure you install the Starblue Valley compatibility files.

### Custom greenhouse building not showing up / can enter broken greenhouse
In order to move the greenhouse to a new area, the warp location needed to be changed. Unfortunately, the greenhouse asset itself can't be moved as it is hard coded in the game, so a custom tile sheet is required to place the greenhouse building in a different area. I have plans to make multiple custom tile sheets that will include different greenhouses, but I need to ask permission from multiple mod authors to use their assets. As for being able to enter the greenhouse, although it's still destroyed, the code that prevents the player from entering the greenhouse is hard coded to a specific tile, where the greenhouse originally is placed. Because of this, you can enter the greenhouse before it's fixed. You can just simply not enter the greenhouse until you fix it via Joja or Community Center. 

The appearance should change automatically with the latest update. If it doesn't work, you may have leftover tilesheets in your Immersive Farm 2's assets folder. Try removing the spring_extras, summer_extras, fall_extras, and winter_extras tilesheets from assets. (Not the ones with 'z' in the name, and not from any of the subfolders deeper than assets!)

### Advanced Location Loader crashes
Advanced Location Loader (ALL) will sometimes crash stating "It failed in the GameLoop.DayStarted Event" or an "Object reference can't be found". This is a current limitation with ALL. These crashes and error occur randomly. ALL doesn't always crash and it is very rare. A temporary fix is to simply restart your game. When ALL 2.0 is released in the future, all custom location loading will be fixed. Until then, you will have to bear with me as my hands are tied in this regard.

### Mod crashed when loading asset 'AdvancedLocationLoader\FakePath_paths_objects\outdoorsTileSheet'
Make sure the Advanced Location Loader folder is placed directly in your Mods folder, not in a subfolder. If you open Mods/AdvancedLocationLoader, you should see a manifest.json right inside it on the first level, not another folder down. ALL will crash for some people when kept in a subfolder. 

### My mini map is the same
NPC Map Locations is required for the mini/world map, and it needs to be installed before SVE so that the assets folder is overwritten correctly. If you are using the Starblue Valley compatibility files, there is currently a bug with the file names. Renaming the PNGs inside the NPCMapLocations/assets/starblue_valley folder to starblue_valley_spring, starblue_valley_summer, starblue_valley_fall, and starblue_valley_winter (instead of sbv_spring etc) should fix it.

### Multiplayer will not let other players join
Versions older than 1.0.6 of Immersive Farm 2 Remastered map didn't have pre-set cabin locations.  You can update to the latest version, or purchase the cabins from Robin before your friends join.

## Ask for help
If you already rechecked the [[install guide]] and none of the above helped, you can ask for help on the mod page or [#modding on the Stardew Valley Discord](https://stardewvalleywiki.com/Modding:Community). **Make sure to include a description of the issue, and [a link to your SMAPI log](https://log.smapi.io/).**