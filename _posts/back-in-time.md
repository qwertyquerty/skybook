---
layout: post
title: Back in Time
description: Explanation and consequences of moving and saving on the title screen
author: spicyjuice04
categories: [Glitches]
tags: [type-glitch, mechanic-memory, mechanic-crash, mechanic-back-in-time, meta-major-glitch]
pin: true
math: true
mermaid: true
date: 2025-12-27 00:00:00
---

## Back in Time Glitch

When resetting the game, either with the Power button on the console or the Game Cube reset combo X+B+Start or resetting the game in the Wii home menu, the game fades out and starts to reset. On the title screen, Link is supposed to move automatically and you can only press A or Start to make the logo appear and then fade out into the file selection screen. However the Back in Time glitch (BiT for short) allows us to move around freely.

### Initialization

When resetting the game, most states Link can be in are overwritten so that nothing unintentional does happen. However there are a few cases that got overlooked that would provide us the ability to move on the Title Screen, if performed frame perfectly during the reset fade-out.

Most noticeably voiding out on the same frame as resetting the game sets the respawn animation on the title screen. This includes any type of voiding including crush voiding, voiding in sand and lava. Important is to not die and only void since dying can't initiate Back in Time to our knowledge. Similarly, using Ooccoo Jr or Ooccoo Sr to warp to a different area, and resetting on the same frame as you warp away, sets the Ooccoo spawning animation on the title screen. 

For trying out different methods of performing this glitch, I recommend doing some math. A void out and respawn is initialized when the game starts loading. For that you should look at a memory values with Dolphin Memory Engine that change in the moment of such a load. Personally I would recommend looking at the memory value `80450CE0`which is a `4 bytes` type. If this value is set to `1`, then a load is initialized. The GC controller reset combo, resetting the game takes `88 frames`. So if you use save states, you can look at the moment the loading is set to `1` without resetting the game, then calculate the `void frame - 88` and if you reset on this frame, Back in Time is initialized.

This allows for us to break out of the cutscene state and move around freely on the title screen.

### Title Screen behavior

The first time you respawn on the title screen, you can move around freely and still make the logo appear by pressing A or Start buttons. The rest of the hud is not visible. You can proceed to the file selection menu like normal when the `Press Start` appears. 

You can delay that the `Press Start` appears by having your first press be picking up Horse Grass. The logo is then also slightly displaced as long as you stay in the cutscene.

You can not pull out the map or the item wheel and also not the pause menu after the first respawn.

### Voiding out once

After voiding out the hud appears and you can not bring out the logo anymore. You can bring out the map, item wheel and pause menu. Since we can bring up the title screen, we can now save the game and select it as a save file. We now keep some properties from the title screen map and transfer them onto a new save file and continue our game from there. More about those properties follows in the next segment.

#### Health

Once Back in Time is initialized, we are on **3 hearts**. The damage we would have taken from the respawn is carried over to our next time we void out. That means performing BiT by voiding, will immediately put us on **1 heart**. Using Ooccoo made us not take damage at all so we stay at **2 hearts** after one time voiding, giving us the chance to void again... which is useless. 

If voiding in lava is queued, then after voiding during BiT, we are put on **0 hearts**. We won't be able to die this way with the logo appearing since the hearts update only after voiding. Meaning upon respawning, we immediately die and trigger [Dying on the Title Screen](/_posts/back-in-time.md#dying-on-the-title-screen)

## Title Screen features

The title screen itself is an overworld map. While it looks like the Eldin Field Map from Hyrule Field `F_SP121` Room 2, it has actually its own map `F_SP102` with its only Room 0. Of course since it should look similarly, the boulders, bridge piece, as well as the owl statue on the Eldin Bridge portion are also present, though some features like the chests are missing. The only other difference aside from there being no enemies, is that there is horse grass at both sides of the Eldin Bridge which are not at those places on the Hyrule Field map when playing the game. Epona is also present on this map on the west side of the title screen map.

Most importantly, this map does not have anything interesting to interact with. There are no loading zones to go through. The only things you can really do here is go to the file selection screen like intended or unintendedly save the game on the title screen or void and die for another map reload.

### Dying on the Title Screen

After dying, you respawn on the Bridge of Eldin on layer 0. Previously we were on layer 10 where the title screen should play out, however layer 0 is used for a different sequence. The game suddenly starts the cutscene of the first King Bulblin encounter. This fight actually takes place on the title screen map on layer 0.

If you do not skip the cutscene, you may see that it is quite weird. Epona gallops in but Link is nowhere to be seen. Furthermore the screen shakes but there are none of the bulblins there who are supposed to spawn. Well that is because our spawn is still our previous spawn point where we voided out on the bridge so Link is now over there, far away from where he was supposed to. From here though we can't do anything.

### Defeating King Bulblin

If you die again or on the first time skipped the cutscene, you start the fight properly. Because you have the Ordon Sword, you can fully complete the next sequence and defeat King Bulblin in the first phase and also the second phase. There are no notable differences aside from having no equipment that you are supposed to have at this point but the fight plays out the same way.

### Twilight Kakariko

After defeating King Bulblin and watching or skipping the cutscene of Collin's rescue in covered in Twilight, you now find yourself inside Kakariko Village in layer 2, even though it is covered in twilight.

This version of Kakariko is basically the state you are supposed to have currently after defeating King Bulblin. Even though it looks like we are in the twilight, the game did not actually care to update the layer to a twilight one after the cutscene though it does set the time of day to midnight. 

Epona is part of this state for the time being so with her we can go to the North Eldin Field if we want. Though if we enter another area while we are on Epona the game will crash, since she is not part of the twilight state's actor list. In North Eldin we can't do anything though. The Rocks blocking the way to Lanayru are gone but even if we reach the Twilight Wall, since we are already in a twilight state, we can't become wolf and enter Lanayru that way, instead it starts a cutscene trying to walk us back, though stopping at the invisible wall of the Lanayru Twilight Wall resulting in a softlock.

#### Corrupting the Twilight Barrier

Technically with [Archive Corruption](/_posts/actor-corruption.md) you can corrupt the Lanayru Twilight barrier to not load, since corrupted archives are preserved through resetting the game. With this, it is possible to explore a little further in Lanayru Twilight. If even the Twilight Bulblins and the Gate between Faron and Lanayru are unloaded, then by going all the way around, it is possible to escape Lanayru Twilight as well, making a full playthrough without saving in Back in Time possible. 

Note: Some things regarding that route have been tested, while others have not. Since [Saving on the Title Screen](/_posts/back-in-time-save.md) is possible and used in speedruns, it is probably too uninteresting to explore further than that. [Archive Corruption](/_posts/actor-corruption.md) is quite crash heavy if done without proper planning in how much memory you permanently corrupt.

### The real Twilight Kakariko

After reloading Kakariko Village, we end up back in the correct twilight layer 14. It is possible to obtain the Kakariko Portal and the Eldin Vessel early now since we can defeat Shadow Beasts with a spin attack of our Ordon Sword, however since we can't transform, it all becomes useless. Since we never had any early progression, we can't transform into wolf in this area and we never unlocked Midna or the senses either so we can't collect the tears of light and can't clear the Eldin Twilight. Furthermore we can't leave Eldin in itself so we are softlocked in this area, unable to progress.

## Initializing Back in Time with certain preconditions

The question answered here is what happens if we try to bring things to back in time with the way respawning works.

When performing Back in Time with an Item in Link's hand, it will briefly appear and load into Back in Time. Unfortunately, once Link gets control, these items are immediately put away by himself because non of these items are either present on the Item Wheel nor on the X or Y buttons.

Performing Back in Time as wolf, doesn't make a difference. You still appear and respawn as human regardless. Even if you try it without Master Sword as wolf, it will still not make a difference.

Lighting might change depending from which area you did perform Back in Time from. For example in a Twilight Area, performing Back in Time there will lead the lighting to be a bit darker than usual. But there are no interesting differences that come from this.

### Bring Back in Time to other maps

This is simply not possible. Even if Back in Time by Dying was possible like in The Wind Waker, we would still only perform Back in Time on the title screen. It has been theorized that bringing the Title Screen logo and thus Back in Time to other maps, would lead to a credits warp, but that really only relies on the fact that Back in Time happens to set spawn `100`. In the Goron Elder interior, this spawn would for example launch the credits. So it is a very unrealistic scenario to happen.

## Back in Time J2D Crash

Perform Back in Time and game over with title-screen UI state active to produce a likely J2D heap exhaustion crash.

{% youtube 9_yOnMgyiA4 %}

## External Sources

ZSR Page: https://www.zsr.gg/tp/bit/back-in-time-glitch

More Back in Time:

[Back in Time Saving](/_posts/back-in-time-save.md)
[Back in Time Equipped (BiTE)](/_posts/back-in-time-equipped.md)