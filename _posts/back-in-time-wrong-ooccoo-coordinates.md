---
layout: post
title: Back in Time Ooccoo Wrong Warp
description: Ooccoo use in Back in Time Equipped
author: spicyjuice04
categories: [Glitches]
tags: [type-glitch, mechanic-memory, map-upper-eldin-field-hyrule-bridge]
date: 2026-02-10 00:00:00
---

The setup for this page requires to perform [Back in Time Equipped](/_posts/back-in-time-equipped.md), you can read this page for further information

## Setup

The glitch here abuses the mechanic of the Stage name and the stage assets desyncing from BiTE. When loading another area leads to the same stage name as the current stage, its assets are not updated. BiTE (will) explain this mechanic further but this is pretty much what this glitch abuses.

For this glitch, we need to obtain an Ooccoo from a Dungeon you can create a valid BiTE save from. These would be Lakebed Temple, Temple of Time, City in the Sky, Arbiter's Grounds and Snowpeak Ruins. Using Ooccoo Sr in the entrances of their dungeons is the key here. After leaving the dungeon, we want to enter that said dungeon again and save the game without retrieving Ooccoo Sr. Some of those dungeons (City in the Sky, Arbiter's Grounds, Snowpeak Ruins) force a cutscene immediately upon entry to retrieve Ooccoo Sr, making saving there with Ooccoo Jr only possible with the use of [Item Wheel Delay](/_posts/item-wheel-delay.md).

With the save inside the dungeon created, now perform BiTE with this save file. If you don't skip the King Bulblin entry cutscene, you should now have the assets of the Title Screen map `F_SP102` but with the stage name of the dungeon. 

### Ooccoo's wrong Coordinates

With the setup complete, using Ooccoo Jr will now make you warp still to the Title Screen map because the current stage name is still the dungeons one, so the game doesn't load the proper dungeon. Unfortunately the place we are being warped to is not a specific spawn point, but rather coordinates that have been saved when using Ooccoo Sr previously. This means that we will spawn at the specific coordinates we would be put of the Dungeon on the Title screen, but it doesn't have any impactful significant use beyond that.

Having set up the Ooccoo from inside a room that is not 0, will cause the warp from Ooccoo Jr to give an **Invalid Read Error**, before the warp ends in an infinite black screen. A room that is not 0 simply doesn't exist on the title screen so without being able to even load assets, the game just can't respond.

#### Stick Link

If the spawn happens to be inside water, Link will look like a stick :]

And this is about it. Besides looking funny and making the attack hitboxes function worse, there is no use to it.

{% youtube neU2FLZtoZQ %}