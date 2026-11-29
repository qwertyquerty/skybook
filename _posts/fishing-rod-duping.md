---
layout: post
title: Fishing Rod Duping
description: Cancel fishing-rod animations to duplicate rods and fill memory.
author: zcanann
categories: [Glitches]
tags: [type-glitch, mechanic-memory]
date: 2026-11-28 00:00:00
---

## Summary

The held Fishing Rod object can be duplicated in Link's hands by interrupting the rod pull-out animation with certain actions.

This can be repeated to fill heap memory, causing other objects to unload, and sometimes triggering [Actor Corruption](/posts/actor-corruption).

## Core Setup

1. Begin pulling out Fishing Rod.
2. Interrupt the animation with certain actions. Notable actions are:
    - Quick transform on HD
    - Epona/Boar mounting
    - Vine/Ladder grabs
3. If successful, the duplicated rod remains and memory usage increases.

See: Rod duping with Epona to perform [North Faron - Early Forest Temple](/posts/north-faron-early-forest-temple-epona-clip).

## Consistency Cues

- For the first dupe, seeing Link still hold rod state while mounted indicates success.
- For later dupes, split fishing lines/bobbers indicate successful dupes; merged lines/bobbers usually indicate failure.
- Rod pull-out sound generally indicates on-time or late input; no sound usually indicates early input.

## Retained Allocations

On GameCube, one duplicate costs approximately:

- **50-51 KiB from GameHeap**, principally the rod actor's solid resource heap;
- **5-6 KiB from ZeldaHeap**, including the process object and associated
  actor-management allocations.

Normally, putting the rod away would free both allocations. The interrupted pull-out path loses the ownership needed to perform that teardown, so the allocations remain live. This is why the effect accumulates even when the duplicated rod is no longer visually obvious.

This memory pressure can cause the following potential outcomes:
- An actor process cannot be allocated.
- The process exists but its solid heap or model resources fail.
- A cutscene or message archive cannot obtain its requested block.
- A mandatory user of the missing resource dereferences null and crashes.

These outcomes are dependent on memory pressure, memory fragmentation, and which objects are being actively loaded.

Changing maps frees duplicated rods, so this glitch cannot be used to transfer heap pressure between maps, unless paired with Actor Corruption.

## Documented Uses

### South Faron Epona OoB

Duping to low memory can fail a South Faron load transition, enabling Epona out of bounds and early access paths such as [North Faron - Early Forest Temple](/posts/north-faron-early-forest-temple-epona-clip).

Example 1:
{% youtube 9RYJLl6lplQ %}

Example 2:
{% youtube kz8CTf5WRhw %}

### City Gate Unload

Around 23-24 dupes on City vines (plus a boomerang throw before the door) can unload the gate to Aeralfos, skipping rooms in [City in the Sky - Gate Unload](/posts/city-in-the-sky-gate-unload).

Example:
{% youtube 1CCt1EB1S7E %}

## Related

- [Fishing Rod Item Obtain Dupe](/posts/fishing-rod-item-obtain-dupe)
- [Actor Corruption](/posts/actor-corruption)
- [Mistargeted DMA](/posts/mistargeted-dma), which begins from more extreme
  heap pressure and a current-heap restoration failure


## Unsolved Wii Groto Dupe

There is an old, grainy video of a player who appeared to have duplicated a Fishing Rod in Groto 5, despite not having any ladders, vines, Epona, boars, etc.

It is currently not known how the dupe was achieved.

See: [Rod Dupe in Grotto 5](/posts/rod-dupe-in-grotto-5)

## Additional Notes

https://discord.com/channels/83003360625557504/354966434243280896/607346228338098186

Dragonbane0 initial investigation notes:
```
dragonbane0 [ZSR],  — 8/3/19, 3:57 PM
Calls that come after the rod pull and thus technically can work:

Status: WORKS

daAlink_c::setClimbStartNotGround (re-grabbing something climbable mid-air, e.g. ladders, vines)
daAlink_c::checkNormalAction --> daAlink_c::procHorseRideInit (getting on Epona or Boar)
daAlink_c::checkGroundSpecialMode --> daAlink_c::procCoMetamorphoseInit (force transform, triggered when you are standing on special ground, e.g. black fog) (HD can trigger this at any point using quick transform)
daAlink_c::checkNormalAction --> daAlink_c::procBoardRideInit  (pressing A to get on the ice board in Snowpeak)
daAlink_c::checkNormalAction --> daAlink_c::procGoatCatchInit (catching an angry goat on the ranch with pressing A)

Status: Works, but not accessible while pulling rod

daAlink_c::checkNormalAction --> daAlink_c::changeCutFast (A to mortal draw, can't trigger it after pulling rod)
daAlink_c::checkGroundSpecialMode --> daAlink_c::procGoatMoveInit (entering the goat wrangling minigame in Ordon Day 2)
daAlink_c::checkGroundSpecialMode --> daAlink_c::procSumouReadyInit (entering sumu wrestling)
daAlink_c::checkGroundSpecialMode --> daAlink_c::procCanoeJumpRideInit (entering the canoe after the little auto hop, only accessible using cheats)
daAlink_c::checkGroundSpecialMode --> daAlink_c::procBoardWaitInit (idling while on the ice board)
daAlink_c::procFishingFoodInit (putting worms/bee larva onto the rod, can't pull a rod and use a bottle at the same time atm)
daAlink_c::procBossBodyHangInit (grabbing onto Morpheel/Agorok)
daAlink_c::procRoofHangStartInit (hanging from a roof, which in this case means e.g. the vines in Lakebed on the ceiling where you can hang on)
daAlink_c::procSpinnerReadyInit (riding the spinner, doesnt work as you cant equip the spinner while pulling rod)
daAlink_c::procHawkCatchInit (if you could catch a hawk while pulling rod this would work)

Status: Idk what these are

procCutFinishJumpUpInit (seems related to backslice after a sideroll)
checkCaughtEscapeCutTurn (no clue)
checkBoomerangCarry (related to boomerang carrying items)
daAlink_c::procCopyRodReviveInit (something with the rod, maybe the short ingame cutscene where it gets re-activated) 
daAlink_c::procPickPut (no clue)
daAlink_c::setKandelaarMtx (something with the lantern)
```

## External Sources

ZSR page: https://www.zeldaspeedruns.com/tp/tech/actor-duping
