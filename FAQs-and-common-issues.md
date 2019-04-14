← [[Home]]

This page provides answers for common questions and issues.

## Contents
* [General FAQs](#general-faqs)
  * [Will SVE be updated for Stardew Valley 1.4?](#will-sve-be-updated-for-stardew-valley-14)
  * [Does SVE work in multiplayer?](#does-sve-work-in-multiplayer)
  * [Does SVE work with Longevity?](#does-sve-work-with-longevity)
  * [Where are Sophia, Andy, Susan, and the Jenkins'?](#where-are-sophia-andy-susan-and-the-jenkins)
* [Common issues](#common-issues)
  * [No trees/grass, or bushes are glitched](#no-treesgrass-or-bushes-are-glitched)
  * [Conflict with another mod that changes maps](#conflict-with-another-mod-that-changes-maps)
  * [Forest map not loading, SMAPI says it's loaded twice](#forest-map-not-loading-smapi-says-its-loaded-twice)
  * [Warping from forest to immersive farm drops you in the lake](#warping-from-forest-to-immersive-farm-drops-you-in-the-lake)
  * [Town has pink flowers instead of buildings/crops](#town-has-pink-flowers-instead-of-buildingscrops)
  * [Grass around dog house on the Immersive Farm map is a different color](#grass-around-dog-house-on-the-immersive-farm-map-is-a-different-color)
  * [Custom greenhouse building not showing up / can enter broken greenhouse](#custom-greenhouse-building-not-showing-up--can-enter-broken-greenhouse)
  * [Advanced Location Loader (ALL) crashes](#advanced-location-loader-crashes)

## General FAQs
### Will SVE be updated for Stardew Valley 1.4?
Yes.

### Does SVE work in multiplayer?
Yes, as long as you build cabins first on the Immersive Farm 2 Remastered map.

### Does SVE work with Longevity?
Yep!

### Where are Sophia, Andy, Susan, and the Jenkins'?
Those NPCs will be added in a future version of SVE.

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

### Town has pink flowers instead of buildings/crops
Karmylla's mod is required mod for the Pelican Town map and respective festivals (see requirements). Make sure you install her mod, then re-install SVE.

### Grass around dog house on the Immersive Farm map is a different color
Make sure you install the Starblue Valley compatibility files.

### Custom greenhouse building not showing up / can enter broken greenhouse
In order to move the greenhouse to a new area, the warp location needed to be changed. Unfortunately, the greenhouse asset itself can't be moved as it is hard coded in the game, so a custom tile sheet is required to place the greenhouse building in a different area. This is also the reason why there are two versions of the tile sheet, one with the greenhouse fixed and the other being broken. I have plans to make multiple custom tile sheets that will include different greenhouses, but I need to ask permission from multiple mod authors to use their assets. As for being able to enter the greenhouse, although it's still destroyed, the code that prevents the player from entering the greenhouse is hard coded to a specific tile, where the greenhouse originally is placed. Because of this, you can enter the greenhouse before it's fixed. You can just simply not enter the greenhouse until you fix it via Joja or Community Center.

### Advanced Location Loader Crashes
Advanced Location Loader (ALL) will sometimes crash stating "It failed in the GameLoop.DayStarted Event" or an "Object reference can't be found". This is a current limitation with ALL. These crashes and error occur randomly. ALL doesn't always crash and it is very rare. A temporary fix is to simply restart your game. When ALL 2.0 is released in the future, all custom location loading will be fixed. Until then, you will have to bear with me as my hands are tied in this regard.