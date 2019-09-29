← [[Home]]

This page helps with common issues. See [[Home]] for the install guide, FAQs, etc.

## Contents
* [Basics](#basics)
  * [Known bugs](#known-bugs)
  * [Incompatible mods](#incompatible-mods)
  * [Recheck install instructions](#recheck-install-instructions)
* [Common issues](#common-issues)
  * [...contains files, but none of them are manifest.json](#contains-files-but-none-of-them-are-manifestjson)
  * [Trees/debris/grass/bushes are glitched everywhere](#Trees/debris/grass/bushes-are-glitched-everywhere)
  * [A bush is blocking the Adventurer's Guild](#A-bush-is-blocking-the-Adventurer's-Guild)
  * [Conflicts with other mods that change maps, maps loaded twice](#conflicts-with-another-mods-that-change-maps-maps-loaded-twice)
  * [Town has pink flowers instead of buildings/crops](#town-has-pink-flowers-instead-of-buildingscrops)
  * [Strings/StringsFromMaps when inspecting](#stringsstringsfrommaps-when-inspecting)
  * [Double greenhouses (greenhouse drawn in default location in the water) (IF2R)](#double-greenhouses-greenhouse-drawn-in-default-location-in-the-water-if2r)
  * [Warp Problems from Forest, Bus Stop, Oasis etc (IF2R)](#warp-problems-with-forest-bus-stop-oasis-etc-if2r)
  * [Grass around farm's dog house is a different color (IF2R)](#grass-around-farms-dog-house-is-a-different-color-if2r)
  * [Can enter broken greenhouse, or farmhand's greenhouse doesn't get repaired (IF2R)](#can-enter-broken-greenhouse-or-farmhands-greenhouse-doesnt-get-repaired-if2r)
  * [Custom greenhouse interiors/exteriors (IF2R)](#custom-greenhouse-interiorsexteriors-if2r)
  * [Multiplayer will not let other players join (IF2R)](#multiplayer-will-not-let-other-players-join-if2r)
  * [My mini map is the same](#my-mini-map-is-the-same)
  * [My game or save won't load](#my-game-or-save-wont-load)
* [Ask for help](#ask-for-help)

## Basics
### Known bugs
* Bushes are sometimes rendered 'invisible' in the new exterior maps during a season change. This bug is currently being addressed. The bushes become visible during the next season change, fixing itself. Typing world_bushreset in the SMAPI console is a temporary fix.

* When added to an existing save, grass won't spawn outside the farm. Unfortunately there's no current fix, beyond planting grass yourself.

### Incompatible mods
**Any mods that replace these maps are incompatible:**

* _Exterior Maps_: Town, Forest, Backwoods, Beach, Mountain, Railroad, Summit, Desert, Skull Cavern, and any festival maps. If you use Immersive Farm 2 Remastered, that list also includes Bus Stop, Greenhouse and Farm Cave.

* _Interior Building Maps_: Mines, Skull Cavern, AdventureGuild, AnimalShop, ArchaeologyHouse, Blacksmith, Club, ElliottHouse, FishShop, HaleyHouse, HarveyRoom, Hospital, JoshHouse, LeahHouse, ManorHouse, Saloon, SamHouse, SandyHouse, ScienceHouse, SebastianRoom, SeedShop, Trailer, Trailer_big, WitchHut, WizardHouse and WizardHouseBasement.

**Incompatible Mods:**

* _Looking For Love_: This mod patches interiors such as the Wizard's tower and the Oasis. This incompatibility will cause players to warp into incorrect coordinates (back of wizard's house and middle of the body of water at the oasis).

* _Extended Mine Carts_: Some warps teleport players inside of buildings objects, preventing movement.


### Recheck install instructions, update required mods
If something went wrong, _make sure you follow the [[install guide]] exactly._ This mod is complex and needs to be installed in a very specific way.

## Common issues
### ...contains files, but none of them are manifest.json

The `Stardew Valley Expanded` folder doesn't itself go into mods - it has folders *inside* it that need to be opened. Double-check the install guide and compare how your Mods folder looks to the screenshots. Once everyone is moved out of this folder, it can be removed entirely.

### Trees/debris/grass/bushes are glitched everywhere
That happens when the vanilla maps are loaded or with pre-existing saves. You need to download [Instant Grow Trees](https://www.nexusmods.com/stardewvalley/mods/173) and [Entoarox Framework](https://www.nexusmods.com/stardewvalley/mods/2269), play for one day, then enter <code>world_bushreset</code> into the SMAPI window to fix it. Unfortunately, nothing can be done about the grass not spawning except manually planting the grass yourself. Glitched debris and trees will need to be manually removed via debug mode or [No Clip](https://www.nexusmods.com/stardewvalley/mods/2820).

### A bush is blocking the Adventurer's Guild
This happens due to not replacing the town.xnb file within the contents folder of the game directory and watching the introduction cutscene. Use [Entoarox Framework](https://www.nexusmods.com/stardewvalley/mods/2269) to enter <code>world_bushreset</code> into the SMAPI window to fix this issue. Glitched debris in the community keg/barrel area and by the Joja truck will need to be manually removed via debug mode or [No Clip](https://www.nexusmods.com/stardewvalley/mods/2820).

### Conflicts with other mods that change maps, maps loaded twice
SVE replaces nearly every map in the game, and will revert changes made by maps Loaded with Content Patcher. Karmylla's maps replace the town map and all vanilla interiors, and if another mod also Loads the same map, neither will work. See the included Installation Guide for how to enable compatibility with supported mods.

(Note: replacing the SVE map files directly is not recommended, since that will break many SVE events that expect the SVE map layouts.)

### Town has pink flowers instead of buildings/crops
Make sure you've installed Karmylla's Immersive Maps, that you've got the SVE Edition and not the original, and that you don't accidentally have both the original and SVE editions at the same time. If you've updated from an earlier version of Karmylla's maps, there may have been a folder name change that left you with two copies of the same mod, so removing the earlier version should fix that, too.

### Strings/StringsFromMaps when inspecting
Something has gone wrong with the main SVE installation. Make sure that you installed the main SVE download from its Nexus page, and that you have a folder called `[CP] Stardew Valley Expanded` in your Mods folder (not `Mods/Mods` or `Mods/Stardew Valley Expanded/Mods`). Check that you have TMXLoader and PyTK installed, and that Content Patcher is up to date.

### Warp Problems with Forest, Bus Stop, Oasis, etc (IF2R)
For warps from the Forest and BusStop, check that your version of Immersive Farm 2 Remastered is version 1.1.4 or higher. It should have a [TMX] Immersive Farm 2 Remastered folder in addition to the [CP] and [FTM] folders. If you use SaveAnywhere or cheat mods to visit other maps without leaving the farmhouse normally, the warps will not be updated until the first time you enter the farm map.

For warps from Sandy's house, or the Wizard's tower, make sure you are not using a mod with conflicting maps, such as Looking For Love. (That particular mod has a config.json you can disable Sandy and the Wizard in.) Multiple mods trying to load the same map make neither load, which in addition to dumping you in the water can lock up the game when scripted content tries to path NPCs or the player into areas that don't exist. 

### Double greenhouses (greenhouse drawn in default location in the water) (IF2R)
Check if you are using a mod that modifies the `houses` file, like a seasonal buildings mod, or HD Sprites. If you're using a buildings mod that is overriding IF2R's "blanking" of the greenhouse, you can open `[CP] Immersive Farm 2 Remastered/manifest.json` in a text editor and add an optional dependency on that mod. For example, adding a dependency on Elle's Seasonal Buildings to make sure IF2R goes last:

```
"Dependencies": [
   {
      "UniqueID": "Elle.SeasonalBuildings",
      "IsRequired": false
   }
]
```

(This shouldn't actually be necessary for Elle's buildings, just an example.) You can find the UniqueID of the mod you want to load after by opening its `manifest.json` in its own mod folder, and checking the `UniqueID` field there.

For HD Sprites, you can open its `config.json` and disable its `houses` edit from there. 

### Can enter broken greenhouse, or farmhand's greenhouse doesn't get repaired (IF2R)
The greenhouse's broken/fixed status should correctly reflect whether or not you've completed the relevant bundle, now. Make sure you're using version 1.1.4 or higher for the multiplayer fix, and that both players have installed all three parts of the IF2R download. If anyone is missing the `[TMX] Immersive Farm 2 Remastered` pack, the greenhouse won't work for them.

### Custom greenhouse interiors/exteriors (IF2R)

IF2R can now use custom greenhouse interiors and exteriors! They need to be installed in a specific way in order to be compatible. 

To use a new greenhouse interior, download the map you want to use and copy its map file (`.tbin`) and associated tilesheets (`.png`) to the `[CP] Immersive  Farm 2 Remastered/overrides` folder. The map file needs to be named Greenhouse.tbin -- if it's not called that already, rename it! It should look something like this:
![For DaisyNiko's Oasis Greenhouse](https://cdn.discordapp.com/attachments/156109690059751424/592795443411550208/greenhouseoverride.png)

That's it! Don't install the rest of the downloaded greenhouse mod, or you'll get errors about more than one more trying to load the greenhouse. Just copy those files into IF2R's overrides folder and leave the rest out.

Similar to the above, you need `spring_houses.png`, `summer_houses.png`, `fall_houses.png`, and `winter_houses.png` in the overrides folder to use a custom greenhouse appearance. Just rename the files you have if necessary. (If this doesn't work, check the `[CP] Immersive Farm 2 Remastered/assets` folder for seasonal houses pngs and remove them. These are extra and should be removed in later versions.)

**Note**: Seasonal greenhouse *maps* are not currently supported by this method. To use a seasonal greenhouse map like Spacious Greenhouse, or Pookachu's Seasonal Greenhouse, you'll also need to overwrite the `content.json` in the `[CP] Immersive Farm 2 Remastered` folder [with this one](https://cdn.discordapp.com/attachments/156109690059751424/609080138176659476/content.json). Naming scheme is `greenhouse_spring.tbin`, `greenhouse_summer.tbin`, etc.

### Multiplayer will not let other players join (IF2R)
Versions older than 1.0.6 of Immersive Farm 2 Remastered map didn't have pre-set cabin locations.  You can update to the latest version, or purchase the cabins from Robin before your friends join.

### My mini map is the same
NPC Map Locations is required for the mini/world map. Make sure it's installed, and that the folder name is `NPCMapLocationsSVE`. If NPC Map Locations itself is working but your world map is vanilla, you may be using a mod that tries to load the same map, such as an older recolor. These can sometimes be disabled in the mod config, while other mods may require editing the content.json to remove the relevant patch. A [SMAPI log](https://log.smapi.io) will help identify the mod in question. 

### My game or save won't load
If you are using a Mac OS and get an error such as `System.IO.FileNotFoundException: Could not find file "/Users/User/Library/Application Support/Steam/steamapps/common/Stardew Valley/Contents/Resources/Content/Maps/MenuTiles.xnb"`, then you have accidentally deleted your Content folder while installing/updating.  See [this page](https://stardewvalleywiki.com/Modding:Player_Guide/Troubleshooting#Reset_your_content_files) for information on how to reset your content files.  Make sure when installing this file on Mac that you hold the `Option` key the entire time you are dragging the folder over.  Note that the Content folder for SVE is only needed for a new game that does NOT have the `Skip Intro` box checked and will be not needed at all when Stardew Valley 1.4 comes out.

If your save will not load, you may have an issue with one of the custom NPCs.  The most common situation is when you have married an SVE NPC and then remove them from the game.  See [this page](https://stardewvalleywiki.com/Saves#Remove_an_NPC) for information on how to edit your save to remove their data.  This will not remove the friendship data unless you also do the second step, so you can always reinstall the NPC in the future if you wish.

## Ask for help
If you already rechecked the [[install guide]] and none of the above helped, you can ask for help on the mod page or [#modding on the Stardew Valley Discord](https://stardewvalleywiki.com/Modding:Community). **Make sure to include a description of the issue, and [a link to your SMAPI log](https://log.smapi.io/).**