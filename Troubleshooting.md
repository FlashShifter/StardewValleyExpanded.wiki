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
  * [My mini map is the same](#my-mini-map-is-the-same)
  * [Multiplayer will not let other players join](#multiplayer-will-not-let-other-players-join)
* [Ask for help](#ask-for-help)

## Basics
### Known bugs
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
Make sure you are using the latest versions of SVE and Immersive Farm 2 Remastered, and are not using any other maps that replace the forest.

### Warping from forest to immersive farm drops you in the lake
This should no longer happen with the latest versions of SVE and Immersive Farm 2 Remastered.

### Warping from bus stop to immersive farm is glitched
Immersive Farm 2 Remastered is only compatible with the standard farm.  Either start a new save file or [edit your save file](https://stardewvalleywiki.com/Saves#Edit_a_save).  If you are unsure of how to do this, please ask for help.

### Town has pink flowers instead of buildings/crops
Karmylla's mod is required mod for the Pelican Town map and respective festivals (see requirements). Make sure you install the SVE version of her mod.

### Grass around dog house on the Immersive Farm map is a different color
Make sure you're using a supported recolor (currently only eemie's or starblue).

### Custom greenhouse building not showing up / can enter broken greenhouse
The greenhouse's broken/fixed status should correctly reflect whether or not you've completed the relevant bundle, but it still doesn't work with custom greenhouse interiors without map editing. To use a custom exterior, find the seasonal houses.png files from your desired recolor, and rename them to `spring_houses.png`, `summer_houses.png`, etc. Then replace the ones in the `[CP] Immersive Farm 2 Remastered/assets` folder. 

### My mini map is the same
NPC Map Locations is required for the mini/world map, and it needs to be installed before SVE so that the assets folder is overwritten correctly. If you are using the Starblue Valley compatibility files, there is currently a bug with the file names. Renaming the PNGs inside the NPCMapLocations/assets/starblue_valley folder to starblue_valley_spring, starblue_valley_summer, starblue_valley_fall, and starblue_valley_winter (instead of sbv_spring etc) should fix it.

### Multiplayer will not let other players join
Versions older than 1.0.6 of Immersive Farm 2 Remastered map didn't have pre-set cabin locations.  You can update to the latest version, or purchase the cabins from Robin before your friends join.

## Ask for help
If you already rechecked the [[install guide]] and none of the above helped, you can ask for help on the mod page or [#modding on the Stardew Valley Discord](https://stardewvalleywiki.com/Modding:Community). **Make sure to include a description of the issue, and [a link to your SMAPI log](https://log.smapi.io/).**