---
layout: post
title: Back in Time Save
description: Back in Time variant for copying progress from File 0 onto another file
author: spicyjuice04
categories: [Glitches]
tags: [type-glitch, mechanic-memory, mechanic-back-in-time]
date: 2026-02-16 00:00:00
---

## Saving on the Title Screen

When resetting the game, most properties get reset to some default value, including Link's and Epona's names just being *Link* and *Epona*. But there are some properties part of the title screen that you do not have at the start of the game, but can still get carried over when saving the game. Those include:

 - Ordon Sword 
 - Hylian Shield 
 - Hero's Tunic
 - Epona Tamed Event Flag `0x06` on offset `0x01`
 - Default save location `F_SP108` in Room 1 with save point 0 (Faron Spring)

After selecting that specific save you spawn in the Spring of Faron Woods, the map for `F_SP108` that you are first supposed to enter in the second day of Ordon after the Slingshot and Sword tutorials. Of course you could also enter this area just with [Ordon Gate Clip](/_posts/ordon-gate-clip.md) like performed earlier, however then you do not have the properties of the title screen like you do now.

### Collection

While we have now obtained the Ordon Sword, Hylian Shield and Hero's Tunic early, they are not actually inside our inventory. If we try to replace them and equip something else, we can not equip it back since it is not there. They are functional though as if we do have them to some extend. For example, as human you can't pick up the Master Sword with the Ordon Clothes since the game crashes when attempting to play the cutscene, but with the Hero's Clothes we get from Back in Time, we can obtain it as a human early. Also the Ordon Sword is a weapon to deal decent damage at the start of the game.

Since the items are not part of the inventory, in some cases the game still assumes you do not have them. For example the hidden skill `Shield Attack` is unobtainable with the Hylian Shield you get from BiT. The Hero's Shade expects you to have a shield to learn that hidden skill and assumes that you don't have one despite you wearing the Hylian Shield from BiT. In that case you should buy another one.

### Consequences of Epona Tamed Flag

The Epona taming sequence is a key story progression in the game. This specific flag allows for you to ride Epona again after she had been stolen on Ordon Day 3 and its corresponding Event Flag `0x05` on offset `0x80` got set. So after that flag has been set, Epona is now obtainable the whole time from the start of the game, as long as she is part of the actor list.

The Area State Calculation in Ordon Village. Since the area state calculation are a bunch of if statements, the first one goes through. The developers have ordered those statements in an order that the first if statement is supposed to happen last in the game, after all the other parts have already been completed long ago. Let's look into the state calculation of Ordon Village.

```c++

 // Stage is Ordon Village
            else if (!strcmp(i_stageName, "F_SP103"))
            {
                // Room is Main Village
                if (i_roomNo == 0) {
                    // Tamed Epona
                    if (dComIfGs_isEventBit(dSv_event_flag_c::saveBitLabels[56])) {
                        o_layer = 4;
                        dComIfG_get_timelayer(&o_layer);
                    }

                    // Cleared Faron Twilight
                    else if (dComIfGs_isDarkClearLV(0))
                    {
                        o_layer = 2;
                        dComIfG_get_timelayer(&o_layer);
                    }

                    // Escaped Hyrule Castle Sewers (1st Time)
                    else if (dComIfGs_isEventBit(dSv_event_flag_c::saveBitLabels[47]))
                    {
                        o_layer = 1;
                    }

                    // Finished Ordon Day 2
                    else if (dComIfGs_isEventBit(0x4510))
                    {
                        o_layer = 7;
                    }

                    // Finished Ordon Day 1
                    else if (dComIfGs_isEventBit(0x4A40))
                    {
                        o_layer = 0;
                    } else {
                        o_layer = 6;
                    }
                }
            ...
            }
```

Since the Epona Tamed Flag has been set, the first if statement is already true. So the layer will be set to 4 and the other conditions will get ignored. This also means that you can't go back to previous states. This means that the items that you were supposed to have up until this point, which are the Fishing Rod, Milk Bottle, Slingshot, (Real) Ordon Sword and Ordon Shield are all unobtainable.

Because of the Epona Tamed Flag however, another event gets possible to trigger. The Iron Boots inside Bo's House are obtainable now.

### Beating the game with BiT

To beat the game with BiT, we need to find ways that make it possible to skip the items that are unobtainable. The first obstacle is right when entering Faron Twilight, Midna wants to obtain the Ordon Sword and Ordon Shield from the village. Since the Epona Tamed flag changed the state, meeting this requirement becomes impossible. Fortunately, there is a Bulblin in the Area that helps jumping over the trigger, resulting in skipping this sequence all together and skipping their requirements. We call this [Sword and Shield Skip](/_posts/Sword-and-shield-skip.md)

The Fishing Rod *or actually the Coral Earring* is another item you are supposed to need later in the game to fish a Reekfish for its scent to climb up Snowpeak Summit. Fortunately with another glitch, that being [Map Glitch](/_posts/map-glitch.md), you can climb the Summit freely without the requirement of the scent. This glitch is not possible on certain versions of the game, but even those could get around it with [Wolfos Superjump](/_posts/snowpeak-summit-wolfos-superjump.md).

Now that we know beating the game is possible, we want to perform Back in Time as early as possible. In the Moonjump speedrun category, that can be done in the first room of the game, however to our current knowledge, in the base game we can only perform it the quickest after [Ordon Gate Clip](/_posts/ordon-gate-clip.md).

## Notes

- Pairing this setup with [Infinite Bomb Arrows](/posts/zoras-river-infinite-bomb-arrows) can carry bombs/arrows into the resulting BiT save state.

## External Sources

ZSR page: https://www.zeldaspeedruns.com/tp/bit/back-in-time-save
Related setup page: [Back in Time Equipped](/posts/back-in-time-equipped).
