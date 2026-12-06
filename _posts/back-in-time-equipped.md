---
layout: post
title: Back in Time Equipped
description: Explanation of the wrongwarp into the King Bulblin Fight
author: spicyjuice04
categories: [Glitches]
tags: [type-glitch, mechanic-memory, mechanic-back-in-time]
pin: true
math: true
mermaid: true
date: 2025-12-30 00:00:00
---

Aka *BiTE*

This page is a continuation of the [Back in Time](/posts/back-in-time) page.

## Initialization

During Back in Time, make the logo appear. Then void out and while falling press A or Start to come to go to the file selection menu. If done correctly, you should hear Link's falling scream and the void out sound while you are transitioning to the file selection menu. This causes the game to pause the reload of the map until the next load. This load does not include resetting the game as this resets the voiding property since , unlike Back in Time, this doesn't happen on the same frame as the reset.

### File selection

After selecting a file and pressing Start, on the transition to the TV Settings Screen, the game updates your Save information. This includes everything on that file including equipment, flags and save stage information. After the screen fades to black from the TV Settings screen, the property of save stage information get applied to the location where Link should spawn now. 

Respawning from a void is a load where the game reuses the same assets as it just had. The reason it happens is because it compares the `Next Stage` and the `Current Stage` strings. If they match at the point where a respawn is initiated, there is no need to read a new stage arc, saving a bit on loading time. Since we select a save file after the respawn load has been initiated, we cause a **desync** between **assets** and **stage name**. 

*This information doesn't yet go over to why certain saves work or not so please continue reading to get an understanding*

## Stage String information

By selecting a save file, our `Next Stage` becomes the stage string we have on the save file. It also updates the `Current Stage` string after the game has completed its fade to black for the new load. The assets used are still of the Title Screen Stage `F_SP102` with the game treating it as a different stage.

### Stage Properties

The stage string sets other properties hardcoded to the `Current Stage`. The game ignores the fact that the `Current Stage` and the assets do not match and still applies its usual stage properties to the stage. There are a lot of them and not all are thoroughly documented. The examples we do know of are the following:

- Background
- Lighting
- Twilight State
- Area Banner
- Music
- Audio Banks (King Bulblin Music may not be suited)
- Epona Speed Dashing Speed
- Epona Spur Presence (Can press A to speed up or not)
- Wolf Dashing Speed
- Stage Layer (see [Layer Impact](/posts/back-in-time-equipped#layers-impact))

## Spawn point information

To understand where the game attempts to spawn Link, we need to understand how the spawn point in this game works. When you boot up the game or reset the game, the save information will set three variables for the save point information. 

First is the variable of the stage we are in. The default one is stage `F_SP108` *South Faron Woods*. The second variable is the room we are currently in of that stage. The default of that is `1` *Faron Spring*. 

The third variable is the spawn point. This game doesn't save the coordinates of where you are standing but instead uses points that set specific coordinates and properties to Link when spawning or respawning on the map. The default of that is set to `0` in that case. With all of this information combined, this determines the exact location Link should spawn in.

### Updating Saving Information

To update the save point information, the `Savmem` actor must be present. This actor updates those mentioned variables every frame if present and it's switch conditions are met (e.g. beating a dungeon). The values each variable gets updated to is determined by the parameters of that savmem actor. If two or more `Savmem` actors are present, then the latest spawned in by the disc updates save info in every frame (see [Adam Glitch](/posts/city-in-the-sky-save-warp-malfunction-adam-glitch)).

Since this actor needs to be present, there are limited save locations we can use.

## Working Save Files

After the initialization is done, the game attempts to spawn Link on the Title Screen map `F_SP102` with the save point information of the save file that got selected. There are of course several cases that the game doesn't load which is a *crash*. This section goes over all the things to keep in mind for the save files that do or do not work.

### Save Room

The assets of the Title Screen map `F_SP102` consists of only has one room. That one is Room `0`. If the save information tries to spawn Link in a room that is not `0` it will result in a crash since no assets of another room number exist in the stage asset files.

### Save Point

If our save location is in room `0` that said room has save points. The save information has to have a save point that exists on the title screen map since those only set Link's properties and coordinates. 

The title screen has 10 save points. Those are: 

 - `0`, `1`, `3`: Spawn on top of Epona
 - `2`, `4`, `5`: Spawn without Epona

 - `20`         : Defeated King Bulblin Cutscene *Warp Kakariko*
 - `53`         : Mirror Chamber Cutscene *Warp Mirror Chamber*
 - `100`        : Demo Movie
 - `101`        : Credits

*Note*: each of these spawn points has coordinates and angle to spawn Link at. For simplicity and simply because the position is quite irrelevant, I did not mention those here.

The spawn points are grouped in different ways depending on how they attempt to spawn Link. The spawn points on top of Epona and without Epona let us play on the title screen itself with its given layers.

For the other spawn points that are specific cutscenes on the title screen, some parts of cutscenes play. After spawning in that area and fading to black, the next cutscene plays. Since the way we spawn is just the basic fade in - fade out, the cutscene on the map itself doesn't play but only the part after. We can't move at all.

### Layers impact

Layers determine the current actors present on the map. Depending on the point we spawn in, the layer can still determine if the actors present can result in a crash or not.

The cutscene spawn points `20`, `53`, and `101` can all spawn Link on all the layers. The demo movie one for spawn `100` is the only exception as it needs the `demo00` actors of it present on the map for the transition. Those only seem to exist on layers `0`, `8`, and `10`.

The spawn points `0`, `1`, `3`, can only spawn Link on actors Epona is part of the actor list. Those working layers are `0`, `4`, `8` and `10`. The other spawn points that don't spawn Epona work on all layers.

Most of the layers are unused and have only the basic actors on them. Some have different backgrounds as they are used for cutscenes. The only Actors present are the basic ones for most. Layers that do have a big impact when spawning without a cutscene spawn point are the layers 0, which start the first phase of the King Bulblin Fight, and layer 4, which starts the second phase of the King Bulblin Fight. 

For the King Bulblin Cutscenes you spawn in, the game always tries to spawn Epona. If the Epona Stolen flag is set and the Epona Tamed flag is not, this will also result in a crash. For the spawns on top of Epona the stage will simply not load and for the spawns without Epona, it results in a *hard crash*

### BiTE Table

DragonBane0 has created a BiTE table with all of the Savmem actors in this game and their effect on BiTE. You can find this table [here](https://docs.google.com/spreadsheets/d/1rrU7KF9PcrdIb-qs2HvGYCCLHY4mQcIPgNvQtwO2Vdo)

To read it, in the first column it mentions the Stage, in the second column the Room, in the third the Savepoint and in the fourth the description of what happens. The Savepoint can look something like this `Global: 00->00`. The Global mentioned in this is the layer. The Savmem actor can either be present in a specific layer or in all layers which then is Global. The second value is the Room and the third is the spawn point. Keep in mind that this table here is displaying values in hex and not in decimal like this page has done

As you can see in this table, there are no valid save points that lead to any of those cutscene spawn points. If they existed, early desert or even a credits warp would be possible. The only saves we can make use of are ones that spawn in the King Bulblin fight.

## King Bulblin Fight

Once a file has been selected where its stage has the Layer 0, we spawn in with the King Bulblin fight and his cutscene starts. When skipping the cutscene, we are using a stage exit point that leads to `F_SP102` meaning the typical desync will stop and the fight plays out like normal. The difference is that we do have all of our equipment and flags from the selected save file. We can even spawn into the fight as wolf, that won't crash.

If we have Layer 4 on the stage, then as mentioned before, the second Phase starts. Here as well, we can skip the cutscene to have the same exit effect to stage `F_SP102` so the stage assets and name are not desynced.

With the Boss Flag active, these cutscenes won't play out at all, so you are forced regardless to play the fight out unless you void.

After beating the second phase of the fight, we end up in Kakariko Village. For speedruns or certain routes this is useful because that is another method to reach this area early.

### Bridge

Interestingly, the event flag `0x0A` on offset `0x20` has impact on BiTE. When the bridge piece is stolen after blowing up the rocks on the path to Lanayru, that flag is set and this bridge piece is also gone from the title screen map. This does have an impact on the second phase of the King Bulblin fight because that means that it can't be completed without a Bow, since King Bulblin just rides into the void.

What is more interesting though is that the event flag `0x0F` on offset `0x08`, which warps the bridge piece back, does not have an impact on the title screen map. The bridge is still gone.

### Not Skipping the Cutscene

In case the cutscene of the King Bulblin fight is not skipped, the game does not properly update the stage and still has the stage properties of the stage, the save from BiTE was used on. So as previously mentioned, the music or Epona's speed modifier can change if your BiTE save is in Faron.

Those properties have not been thoroughly documented but there has not yet been much motivation to look into that since most of the stage properties, with the exception of the layer, are probably not having a big impact on the outcome of the fight.

If stage flags would have been set for the Title Screen map from a different save, that would have been for sure interesting but the game does recognize that we are in Eldin even if the save for BiTE was outside of that region.

### BiTE with Eldin Field

On Layers 0 or 4, where you spawn King Bulblin, if your current stage is `F_SP121`, Room `0`, you will spawn into the stage unable to move after a few frames. So BiTE to this stage would be completely unusable on these layers.

## Respawning and Warping

As mentioned previously in the Initialization of BiTE, if the `Next Stage` and `Current Stage` match on a load, then the game will reuse its current assets. For example, after we perform BiTE with a valid save file, then voiding and respawning will still keep the desync between the assets and the `Current Stage`. Unless the exits we are using are hardcoded to lead to a specific stage (like the Title Screen `F_SP102` when skipping King Bulblin Cutscenes), then we could use those spawn points to lead right back to the Title Screen Stage assets with a new spawn point!

Unfortunately there is no exit point besides `F_SP102` that we can reach within BiTE. The closest we could reach would be starting a BiTE save file with Kakariko's `F_SP109` in Layer `4` Rutela State which starts the second phase, which we can completely fight without skipping the cutscene. Though beating the fight will first load us back with Stage `F_SP102` again with Point `20` for the King Bulblin defeated cutscene, otherwise this would lead us to Point `36`, which would be a crash, but at least a new idea.

### Warping away

Warping to the same stage has the same effect as respawning if the `Next Stage` and `Current Stage` match. If we use a BiTE save file, that has a warp portal in its stage and even in Room `0`, then we can apply the spawn point `-4` on the title screen stage. This is in fact possible with many stages, among them South Faron, Kakariko Village and Zora's Domain as examples. A Portal doesn't exist in the Title Screen stage assets so this spawn point will actually cause an **Invalid Read Error** and crash from garbage data. 

*Note*: I don't remember if this crash could have some important lead but we wrote it off for now

### Ooccoo

If we set our BiTE spawn to be inside a Dungeon, then we can use Ooccoo Jr to lead us to the same stage. Unfortunately, Ooccoo Jr only uses spawn coordinates and angle saved previously by Ooccoo Sr and not the spawn points themselves, meaning they are unusable for what we are trying here. More about it on [Ooccoo in BiTE](/posts/back-in-time-wrong-ooccoo-coordinates).

However what if we happen to have Ooccoo Sr?

Ooccoo Sr will still act as an Overworld Ooccoo. Written to the stage assets are also region flags it needs to use, as well as Ooccoo's state. If we try BiTE normally here, we will get Ooccoo's Note here. If we try to duplicate an Ooccoo onto a different item slot, then we can use the Ooccoo Sr, but it will still use whatever location and coordinates were saved previously by an Ooccoo Sr, acting like an Ooccoo Jr. So even this won't help us for unlocking new spawn points to use.