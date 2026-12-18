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

During Back in Time, make the logo appear. Then void out and while falling press A or Start to come to go to the file selection menu. If done correctly, you should hear Link's falling scream and the void out sound while you are transitioning to the file selection menu. This load does not include resetting the game as this resets the voiding property since, unlike Back in Time, this doesn't happen on the same frame as the reset.

### How does BiTE work? (Brief Summary)

After selecting a file and pressing Start, on the transition to the TV Settings Screen, the game updates your Save information. This includes everything on that file including equipment, flags and save stage information. After the screen fades to black from the TV Settings screen, the property of save stage information get applied to the location where Link should spawn now. 

However Link respawns on the Title Screen with the information of the Save you had. When you start voiding, the game keeps the current stage and room archives in memory in `Stg_00` and `R00_00`.

The reason it happens is because the developers wanted to save on loading time by loading the same stage when you respawn. For that they only check for three things: 

- Are you currently resetting the game?
- Is a particular Next Stage flag enabled?
- Do the Current and Next Stage not match in name?

Voiding does set the Next Stage enabled flag and at the moment the Stage name of the Title Screen `F_SP102` match. So the moment the screen turns black, the game writes the already used arcs in memory, saving a bit on loading time. If anything is currently occupying the `Stg_00` archive, then the next time the game asks for a stage creation, it will use that stage. Since we select a save file after the respawn load has been initiated, we can essentially wrong warp to the Title's Screen stage with all our current progression and in addition cause a **desync** between **assets** and **stage name**. 

## BiTE in thorough Detail

*This is going to be an in depth look through the code of stage creation, deletion and scene changes to solve how BiTE works. If this doesn't interest you, feel free to skip ahead to the [BiTE applications](/posts/back-in-time-equipped#working-save-files)!*

### Voiding and File Selection overlap

To understand how BiTE works, it is important to understand how stage creation and deletion works since it is a complicated process. In addition to that, it is good to know how both are even initiated. The game for that often goes through scene changes. Those are the fade-outs and fade-ins you can see in various cases such as loading zones, cutscenes, voiding and going to the file selection menu. 

`d_a_title.cpp` (debug lines left out)

```c++
void daTitle_c::nextScene_proc() {
    scene_class* playScene;

    //Not black screen already and not resetting
    if (!fopOvlpM_IsPeek() && !mDoRst::isReset()) {
        //Map currently running (Title Screen F_SP102)
        playScene = fopScnM_SearchByID(dStage_roomControl_c::getProcID());
        
        //Request: Change this play scene with the file selection screen (NAME_SCENE)
        fopScnM_ChangeReq(playScene, fpcNm_NAME_SCENE_e, 0, 5);

        mDoGph_gInf_c::setFadeColor(*(JUtility::TColor*)&g_blackColor); //black fade
    }
}
```

`d_s_play.cpp` in `dScnPly_Draw` (voiding also uses it) (debug lines removed)

```c++
    ...
    //Not black screen already and not resetting
    if (!fopOvlpM_IsPeek() && !dComIfG_resetToOpening(i_this)) {

        // Is the Next Stage switch on? It is turned on by voids, loading zones, etc.
        // It stays on until a new play scene turns it off
        if (dComIfGp_isEnableNextStage()) {

            // Which wipe the Next Stage asked for (fade, white flash, etc.)
            u8 wipe = dComIfGp_getNextStageWipe();
            ...

            // Request: Change this play scene (i_this) with a new play scene".
            // The new play scene will read the Next Stage to know what to load.
            int rt = fopScnM_ChangeReq(i_this, fpcNm_PLAY_SCENE_e, l_wipeType[wipe], 5);
            ...
        }
    }
```

Both callers run `fopScnM_ChangeReq`. 

`f_op_scene_req.cpp`

```c++
//inside fopScnRq_Request
    static cPhs__Handler fadeFase[8] = {
        (cPhs__Handler)fopScnRq_phase_IsDoingOverlap, //starts fade-out
        (cPhs__Handler)fopScnRq_phase_IsDoneOverlap, //ends fade-out
        (cPhs__Handler)fopScnRq_phase_Execute, //execute (the general scene change, so deletion and creation of a stage for example)
        (cPhs__Handler)fopScnRq_phase_ClearOverlap, //starts fade-in
        (cPhs__Handler)fopScnRq_phase_IsDoneOverlap, //ends fade-in
        (cPhs__Handler)fopScnRq_phase_Done, //done
        NULL,
        NULL,
    };
```

Crucially, all the execution steps happen between the fade-out ending and the fade-in starting. The request is already there while the game is starting to fade-out but is not fully black yet. What happens when another scene change request happens while the game is still on the first step of fading out? Inside `fopScnM_ChangeReq` are more checks to see if it should run or refuse the scene change while another is already running. In BiTE, these steps would be first Pressing A to advance to the File Selection, while voiding happens after during its fade-out.

`f_op_scene_mng.cpp`

```c++
int fopScnM_ChangeReq(scene_class* i_scene, s16 i_procName, s16 param_3, u16 param_4) {
    //Request the way of how the scene change gets handled
    fpc_ProcID request_id = fopScnRq_Request(2, i_scene, i_procName, NULL, param_3, param_4);
    if (request_id == fpcM_ERROR_PROCESS_ID_e) {
        return 0; //Refused
    }

    l_scnRqID = request_id;
    return 1; //Accepted
}
```

For the scene change request to be refused, `request_id == fpcM_ERROR_PROCESS_ID_e` must be true. So we need to look how this request can be refused in `fopScnRq_Request`

`f_op_scene_req.cpp`

```c++
fpc_ProcID fopScnRq_Request(int i_reqType, scene_class* i_scene, s16 i_procName, void* i_data, s16 i_fadename,
                     u16 i_peektime) {
    ...
    scene_request_class* fade_req = NULL;
    cPhs__Handler* phase_handler = noFadeFase;

    //try to make the order and put it in the scene request queue, calling fpcNdRq_Request
    //i_reqType == 2 for change request
    scene_request_class* req = (scene_request_class*)fpcNdRq_Request(
        sizeof(scene_request_class), i_reqType, (process_node_class*)i_scene, i_procName, i_data,
        &submethod);

    //If even one of these checks refuse, it sets req == NULL
    if (req == NULL) {
        return fpcM_ERROR_PROCESS_ID_e; //Refused
    }
 
    //0x7FFF means that this request wants no fade at all
    //Both voiding and advancing to File Selection are a fade
    if (i_fadename != 0x7FFF) {
        phase_handler = fadeFase;
        fade_req = fopScnRq_FadeRequest(i_fadename, i_peektime); //Tries to start the fade
        //If no fade could be started, throw away the queue order
        if (fade_req == NULL) {
            fpcNdRq_Delete(&req->create_request);
            return fpcM_ERROR_PROCESS_ID_e; //Refused
        }
    }
    ...
}
```

`f_pc_node_req.cpp`

```c++
node_create_request* fpcNdRq_Request(u32 i_requestSize, int i_reqType,
                                     process_node_class* i_procNode, s16 i_procName, void* i_data,
                                     node_create_request_method_class* i_create_req_methods) {
    node_create_request* req;
    switch (i_reqType) {
    ...
    //ignoring other cases. For BiTE only scene changes are used, so we have i_reqType == 2
    case 2:
    //calls fpcNdRq_ChangeNode
        req = fpcNdRq_ChangeNode(i_requestSize, i_procNode, i_procName, i_data);
        break;
    ...
    }
}

...

//following fpcNdRq_ChangeNode in the same file
node_create_request* fpcNdRq_ChangeNode(u32 i_requestSize, process_node_class* i_procNode,
                                        s16 i_procName, void* i_data) {
    static cPhs__Handler methods[6] = {
        (cPhs__Handler)fpcNdRq_phase_IsDeleteTiming, (cPhs__Handler)fpcNdRq_phase_Delete, 
        (cPhs__Handler)fpcNdRq_phase_IsDeleted,      (cPhs__Handler)fpcNdRq_phase_Create, 
        (cPhs__Handler)fpcNdRq_phase_IsCreated,      NULL,
        //wait for delete timing -> delete old scene
        //wait until deleted -> create new scene
        //wait until created
    };

    //if no other order already targets this scene and scene not still being created
    if (fpcNdRq_IsPossibleTarget(i_procNode) == 1 && fpcNdRq_IsIng(i_procNode) == 0) {
        //Finally the order how to handle the scene change
        node_create_request* req = fpcNdRq_Create(i_requestSize);
        if (req != NULL) {
            req->phase_handler = methods;
            req->node_proc.node = i_procNode;
            req->node_proc.id = i_procNode->base.id;
            req->layer = i_procNode->base.layer_tag.layer;
            req->name = i_procName;
            req->data = i_data;
        }
        return req;
    }

    return NULL; //Refused
}

```

So there are two checks still that both need to pass to not refuse the scene change. `fpcNdRq_IsPossibleTarget(i_procNode) == 1 && fpcNdRq_IsIng(i_procNode) == 0` must be true.

```c++
int fpcNdRq_IsPossibleTarget(process_node_class* i_procNode) {
    //The ID of the scene someone wants to replace (playScene)
    fpc_ProcID id = ((process_node_class*)i_procNode)->base.id;
    //Start at the first waiting order in queue
    request_node_class* req_node = (request_node_class*)l_fpcNdRq_Queue.mpHead;

    //Look at every waiting request
    while (req_node != NULL) {
        node_create_request* create_req = req_node->node_create_req;
        //Is this request a either change (2), delete (1), type 4; Does it target the same scene?
        if ((create_req->parameters == 2 || create_req->parameters == 4 ||
             create_req->parameters == 1) &&
            create_req->node_proc.id == id)
        {
            //In BiTE the scene of voiding out is already taken by the progression to the
            //File selection stage. The voids scene change order is refused!
            return 0;
            //As a note, doing it the opposite way or first voiding and then pressing A to advance
            //to the File selection, then this scene change is getting refused instead
        }
        
        //Next scene request
        req_node = (request_node_class*)NODE_GET_NEXT((&req_node->node));
    }

    //No other waiting request. This will work for the first scene request in order. 
    //For BiTE this means that the first scene happens while the other fails. That is why Pressing
    //A on the Title Screen before the voiding is initialized or else the opposite happens
    return 1;
}

```

So here we have the prove that a scene change is refused if another is already running. If a void is happening, we can't also go to the file selection during its fadeout. And vice versa, when the fade for advancing to the File Selection is already happening, we can't complete the scene change of the void. Still just in case, we are going to look at the second check with `fpcNdRq_IsIng(i_procNode) == 0` as well.

`f_pc_node_req.cpp`

```c++
int fpcNdRq_IsIng(process_node_class* i_procNode) {
    request_node_class* req_node;
    //The ID of the scene someone wants to replace (playScene)
    fpc_ProcID id = ((process_node_class*)i_procNode)->base.id;
    //Look at every waiting request
    req_node = (request_node_class*)l_fpcNdRq_Queue.mpHead;
    while (req_node != NULL) {
        node_create_request* create_req = req_node->node_create_req;
        // If creating ID matches
        if (create_req->creating_id == id) {
            return 1; //Scene still being created
        }
        req_node = (request_node_class*)NODE_GET_NEXT((&req_node->node));
    }
    return 0; //Scene not is already created. So the check returns true
}
```

Lastly to get over with that section, we still need to check the code that requests if a fade is already happening in `fopScnRq_FadeRequest`

`f_op_scene_req.cpp`

```c++
static scene_request_class* fopScnRq_FadeRequest(s16 i_procname, u16 i_peektime) {
    overlap_request_class* req = NULL; 

    //Only try if no scene change is currently happening
    if (!l_fopScnRq_IsUsingOfOverlap) {
        //Looks if the fade manager already is processing a fade
        req = fopOvlpM_Request(i_procname, i_peektime);
        if (req != NULL) {
            //Fade is taken, set back to false in the last step of the scene change
            l_fopScnRq_IsUsingOfOverlap = TRUE;
        }
    }

    return (scene_request_class*)req;
}
```

`f_op_overlap_mng.cpp`

```c++
overlap_request_class* fopOvlpM_Request(s16 i_procname, u16 i_peektime) {
    //There is only 1 fade out slot, so only start fade if not taken
    if (l_fopOvlpM_overlap[0] == NULL) {
        l_fopOvlpM_overlap[0] = fopOvlpReq_Request(&l_fopOvlpM_Request, i_procname, i_peektime);
        return l_fopOvlpM_overlap[0];
    }

    return NULL; //Refused
}
```

Technically this block is not reached with just BiTE here since the scene request already refused earlier and thus never started a fade-out. But this check in addition makes BiTE also possible. While the request is asking every frame, it is also refused every frame during the fade to black and stops asking on the blackscreen. 

*Note: In this process I didn't go over how resetting the game is handled at all*

### What does the voiding during the fade do?

We have so far only talked about the scene changes and how the voiding one gets blocked if you do it while a scene change is already happening. But initializing a scene change and respawning isn't the only thing voiding does. Voiding is very simple, because at the moment the voiding is initialized 

`d_a_alink.cpp` in `startRestartRoom`
```c++     
            ...
            setLastSceneDamage(i_dmgAmount, &i_mode);
            dStage_restartRoom(setParamData(dComIfGs_getRestartRoomNo(), start_mode, param_1, 0), i_mode, 0);

            if (mProcID != PROC_DEAD) {
                seStartSystem(Z2SE_FORCE_BACK);
            }
            ...
```

It calls `dStage_restartRoom` in `d_stage.cpp`

```c++
void dStage_restartRoom(u32 roomParam, u32 mode, int param_2) {
    dComIfGp_setNextStage(dComIfGp_getStartStageName(), -1, dComIfGs_getRestartRoomNo(), -1, 0.0f,
                          mode, 0, 0, 0, param_2, 0);
    dComIfGs_setRestartRoomParam(roomParam);
}
```

`dComIfGp_setNextStage` eventually calls `dStage_nextStage_c::set` in `d_stage.cpp`

```c++
void dStage_nextStage_c::set(const char* i_stage, s8 i_roomId, s16 i_point, s8 i_layer, s8 i_wipe,
                             u8 i_speed) {
    if (!enabled) {
        enabled = true;
        wipe = i_wipe;
        wipe_speed = i_speed;
        dStage_startStage_c::set(i_stage, i_roomId, i_point, i_layer);
        if (!strcmp(i_stage, "OPENING")) {
            mDoRst::onReset();
        }
    }
}
```

This sets certain values in the `Next Stage`. Stage Name and Room ID stay, point and layer get set to `-1` and the `enabled` flag gets set. The void outs reload is refused anyways but the enabled flag being set is one crucial difference between loading the File selection normally and performing BiTE when the deletion now starts to run. 

### Stage Deletion

As mentioned previously, the scene change goes in a specific order where it first does a fade-out to black, then once it is black it executes the scene and lastly it fades back in once the execution is completed. The code that gets executed by those handlers are first deleting the old scene and then creating the new scene. The Title screen also does this when changing its scene to the file selection screen, the screen fades to black here and the stage gets deleted. But since we also voided during the fade-out, the `enabled` flag is set and the next stage already prepared even if we change the scene to the file selection screen. Let's go over how the stage deletion behaves in the background when the screen is black and the execution of `dStage_Delete` runs.

```c++
void dStage_Delete() {
    OS_REPORT("dStage_Delete\n");

    char* demoArcName = dStage_roomControl_c::getDemoArcName();
    //If event loaded a cs arc, unload it
    if (*demoArcName != '\0') {
        dComIfG_deleteObjectResMain(demoArcName);
    }

    //Copy current region flags and put them back to the save
    dComIfGs_putSave(dStage_stagInfo_GetSaveTbl(dComIfGp_getStageStagInfo()));
    dStage_roomControl_c::removeRoomDzs();

    //If the game is resetting or no next stage enabled flag or 
    //Next Stage and Current Stage not match
    if (mDoRst::isReset() || !dComIfGp_isEnableNextStage() ||
        strcmp(dComIfGp_getNextStageName(), dComIfGp_getStartStageName()))
    {
        dStage_roomControl_c::destroyMemoryBlock(); //free per room memory block

        //In a dungeon, rename the first letter of the stage arc with X (so Xtg_00)
        if (dStage_stagInfo_GetSTType(dComIfGp_getStage()->getStagInfo()) == ST_DUNGEON) {
            dRes_info_c* info = dComIfG_getStageResInfo("Stg_00");
            JUT_ASSERT(4579, info != NULL);
            *info->getArchiveName() = 'X';
            dComIfGp_setOldMulti(); //Old Room list remembered
        } else {
            dComIfG_deleteStageRes("Stg_00"); //Stage arc Stg_00 freed from memory
            dComIfG_deleteStageRes("Xtg_00"); //Leftover Xtg_00 freed from memory
            dComIfGp_resetOldMulti();         //Rooms list removed
        }
    } else {
        //Nothing is freed, keep Stg_00 in memory
        OS_REPORT(">>> ステージデータ保持！\n"); //"Stage data retained!" debug message
    }

    dComIfG_deleteObjectResMain("Event"); //delete event arcs
    const char* cam_filename = dComIfGp_getCameraParamFileName(0); 
    dComIfG_deleteObjectResMain(cam_filename); //delete camera arcs
    dComIfGp_evmng_remove(); //remove event manager
    dComIfGp_getStage()->init(); //clear parsed stage data
}
```

There is one part here that BiTE can manipulate and that is about the Stage archive `Stg_00`. There are three conditions here mentioned that if either of them is true, its data is deleted and freed from memory. However if all three of those conditions are false, then the stage data is not deleted which will matter in the Stage Creation step that follows afterwards.

The first condition for the stage archive to be freed is that the game is resetting, which we don't do in BiTE, so this condition is false. The next condition checks if the Next Stage flag is not enabled. However since we are voiding, you saw earlier that we did set `enabled = true` in `dStage_nextStage_c::set` so this condition is also false. Lastly, it checks if the Current Stage and the Next Stage do not match in name. Both of those values currently hold the values `F_SP102` for the Title Screen stage which matches and also returns false. So this if block is not run in BiTE and our stage data is retained for the next time we create a stage!

### File Selection

When the scene fades back in, you can see the file selection screen and that is what has been created by the Title's scene execution step. So next let's look at what the title screen actually does when we are selecting a file and go to the TV settings screen

`d_s_name.cpp` in `dScnName_c::changeGameScene`

```c++
void dScnName_c::changeGameScene() {
    if (!mDoRst::isReset() && !fopOvlpM_IsPeek()) {
        dComIfGs_gameStart();

        if (dFs_c->isDataNew(dFs_c->getSelectNum())) {
            dComIfGp_setNextStage("F_SP108", 21, 1, 13);
        }
        
        dKy_clear_game_init();
        dComIfGs_resetDan();
        dComIfGs_setRestartRoomParam(0);
    }
}
```

`d_com_inf_game.cpp`

```c++
void dComIfGs_gameStart() {
    dComIfGp_offEnableNextStage();

    dComIfGp_setNextStage(
        g_dComIfG_gameInfo.info.getPlayer().getPlayerReturnPlace().getName(),
        g_dComIfG_gameInfo.info.getPlayer().getPlayerReturnPlace().getPlayerStatus(),
        g_dComIfG_gameInfo.info.getPlayer().getPlayerReturnPlace().getRoomNo(),
        -1, 0.0f, 0, 1, 0, 0, 0, 0
    );
}
```

The game changes certain values of the `Next Stage` from the Save File. In it the `Name`, `PlayerStatus` (Spawn Point) and `RoomNo`. The Layer is set to `-1`, as in the default Layer the stage should be on. On a new file, these values would be set to `"F_SP108", 21, 1, 13`.

*This information doesn't yet go over to why certain saves work or not so please continue reading to get an understanding*

### Stage Creation

Next up after we fade to black from the TV settings screen, a new `PLAY_SCENE` is created. The way the stage creation works follows the same structure mentioned in the [Framework](/posts/framework#loading-a-new-stage) which I recommend giving a read. For this page to understand the difference BiTE makes in creating the Title Screen Stage even after selecting a save file, we need to dig deeper into the code, while the framework gives a rough overview with graphs and explaining every step of stage creation for any human to get a better understanding. To get a better understand of the following, it is assumed you have read through the stage creation on the framework.

To work with a better example, we are using a Save File everyone in the speedrunning community is familiar with: Ordon Village Bo's House after retrieving the Iron Boots. 

|               | Name      | Room  | Point | Layer |
| :-----------: | :-------- | :---- | :---- | :---- |
| Current Stage | F_SP102   | 0     | 100   | 10    |
| Next Stage    | R_SP01    | 0     | 3     | -1    |
| Stg_00        | F_SP102   | 0     | -     | -     |

We still need to remember that currently `Stg_00` stays in memory

#### phase_1 

```c++

static int phase_1(dScnPly_c* i_this) {
    dStage_roomControl_c::setProcID(fopScnM_GetID(i_this));

    //Current Stage inherits the values from Next Stage
    dComIfGp_setStartStage(dComIfGp_getNextStartStage());

    //If layer is below 0 (-1), and respawning
    if (dComIfGp_getStartStageLayer() < 0 && daPy_py_c::checkRoomRestartStart()) {
        //Layer rules
        int layer = dComIfG_play_c::getLayerNo_common_common(dComIfGp_getStartStageName(), dComIfGp_getStartStageRoomNo(), dComIfGp_getStartStageLayer());
        //If no layer rule, keep the old one
        if (layer < 0) {
            dComIfGp_setStartStageLayer(dComIfGp_getLayerOld());
        }
    

    ...
    dComIfGp_offEnableNextStage(); //Turns the NextStage enabled flag off

    ...
    //If nothing is in Stg_00, it loads the Current Stage data from disc
    //It doesn't load from the disc to save on loading time like for a respawn
    if (dComIfG_syncStageRes("Stg_00") < 0) {
        int rt = dComIfG_setStageRes("Stg_00", NULL);
        JUT_ASSERT(2442, rt == 1);
    }

    return cPhs_NEXT_e;
}
```

The steps it does here, it first updates the `Current Stage` values with the values from `Next Stage`. Afterwards it does a simple layer calcuation if you are currently respawning with layer `-1`. In the case of selecting a layer. Selecting a save always has exit points with layers `-1`, but both `Current Stage` and `Next Stage` have the values `-1` already so the code does nothing really. All other code not shown here is about hardcoded progression overrides if you have specific spawn points which are irrelevant for this section. 
(It should be noted that, while this value stays `-1`, the [Area State Calculation](/posts/state-calculation) checks later for each process and corrects it to `0` if it is `-1` on case by case, so for the tables, it will be changed to `0` on purpose)

Finally, it checks if a stage archive `Stg_00` is already in memory. If there isn't, it will load the new stage with the stage name in `Current Stage`. However as you remember from earlier, we already have `F_SP102` loaded in `Stg_00`.

|               | Name      | Room  | Point | Layer |
| :-----------: | :-------- | :---- | :---- | :---- |
| Current Stage | R_SP01    | 0     | 3     | 0     |
| Next Stage    | R_SP01    | 0     | 3     | 0     |
| Stg_00        | F_SP102   | 0     | -     | -     |

#### phase_1_0

```c++
static int phase_1_0(dScnPly_c* i_this) {
    static char camparamarc[10] = "CamParam";

    int rt = dComIfG_syncStageRes("Stg_00"); //loaded stage archive
    JUT_ASSERT(2469, rt >= 0);

    //stalling until archive finished loading
    if (rt != 0) {
        return cPhs_INIT_e;
    } else {
        dStage_infoCreate(); //parses stage.dzs
        dComIfG_setObjectRes("Event", (u8)0, NULL); //initiates loading event data archive
        dComIfGp_setCameraParamFileName(0, camparamarc);
        dComIfG_setObjectRes("CamParam", (u8)0, NULL); //initiates loading camera parameter archive
        return cPhs_NEXT_e;
    }
}
```

Loading the `Event` and `CamParam` archives are still different steps, however for this step interesting is `dStage_infoCreate` which parses all of the `stage.dzs` info from the discs assets. With BiTE, it loads the assets of `F_SP102`. More about it will be discussed later in the [Stage Properties](/posts/back-in-time-equipped#stage-properties).

#### phase_01 (Audio)

```c++
static int phase_01(dScnPly_c* i_this) {
    //Get Time of Day for. For the audio system
    mDoAud_setHour(dKy_getdaytime_hour());
    mDoAud_setMinute(dKy_getdaytime_minute());
    mDoAud_setWeekday(dKy_get_dayofweek());

    //Is it twilight?
    if (dKy_darkworld_check()) {
        mDoAud_setInDarkness(true);
    } else {
        mDoAud_setInDarkness(false);
    }

    //Audio setup based on current stage name, room and layer
    mDoAud_setSceneName(dComIfGp_getStartStageName(),
                        dComIfGp_getStartStageRoomNo(),
                        dComIfG_play_c::getLayerNo_common(dComIfGp_getStartStageName(), dComIfGp_getStartStageRoomNo(),
                                                                 dComIfGp_getStartStageLayer()));

    //Sound banks preparation
    if (!mDoAud_load1stDynamicWave()) {
        return cPhs_INIT_e;
    } else {
        return cPhs_NEXT_e;
    }
}
```

This phase sets up audio based on info from the time of day, twilights, stage name, room and layer. Since it checks the current values and not the archive, in this case it would be checking for `R_SP01`, Room `0`, Layer `0`, which is the basic interior music. This uses different audio banks from the Title Screen's `F_SP102` and thus could have missing audio banks from music that gets loaded within like the King Bulblin 1 fight music.

#### phase_2 (Particles)

*Not looked into. The Stage Name, Room and Layer are all relevant for this one as well in setting the particles, but it has not been looked into how*

#### phase_3 

*Not looked into.

#### phase_4 (Initialize everything and spawn actors)

```c++
static int phase_4(dScnPly_c* i_this) {
    //Particles scene from loaded Stg_00 archive in phase_2
    if (i_this->sceneCommand) {
        JUT_ASSERT(2610, i_this->sceneCommand->getMemAddress() != NULL);
        dComIfGp_particle_createScene(i_this->sceneCommand->getMemAddress());
        delete i_this->sceneCommand;
    } else {
        dComIfGp_particle_createScene(NULL);
    }

    //Mounts stage message flow archive from loaded Stg_00 archive
    if (i_this->field_0x1d0 != NULL) {
        dComIfGp_setMsgDtArchive(1, i_this->field_0x1d0->getArchive());
        i_this->field_0x1d0->destroy();
    }

    dComIfGp_calcNowRegion(); //Map region calculation based on stage name
    
    ...
    dStage_Create(); //The main part. Reads the stage data and spawns everything

    ...
    return cPhs_NEXT_e;
}
```

*BiTE irrelevant parts left out* 

In this phase everything comes together. Particles scene is carried over from phase two. The message flow archive the stage needs to use is also determined here with the loaded `Stg_00` archive. The Title Screen `F_SP102` uses message group 8 (which could be relevant for [Overworld Ooccoo](/posts/overworld-ooccoo)). 

The Map region is also calculated here. The Map Region is calculated based on the Stage Name, so if you open the map, you will see that with the stage name `R_SP01`, you will see the map already being inside the Ordon Region, with your own location being where the door normally is. This is of course for an interior, if you did it with the overworld, for example Ordon Ranch `F_SP00`, you will see that while on the map you appear with the Ordon Ranch part highlighted, but your map positions being way further on the edge. *This behavior has not been further documented here on why it happens. Just a little funny*

The most important part comes though with `dStage_Create`

```c++
void dStage_Create() {

    //Loading stage.dzs from loaded Stg_00
    void* stageRsrc = dComIfG_getStageRes("stage.dzs");

    //Read everything of the Stage
    dStage_dt_c_stageLoader(stageRsrc, dComIfGp_getStage());
    daSus_c::execute();

    //Decide which room to load
    if (dComIfGp_getStartStageRoomNo() >= 0) {
        int status = dStage_roomInit(dComIfGp_getStartStageRoomNo());
    }

    *dStage_roomControl_c::getDemoArcName() = 0; //cutscene archive
    dKankyo_create(); //create environment actors (lighting, weather, this kind of stuff)

    //If the loaded Stg_00 archive has a sky model, use it
    if (dComIfG_getStageRes("vrbox_sora.bmd")) {
        fopAcM_Create(fpcNm_VRBOX_e, NULL, NULL);
        fopAcM_Create(fpcNm_VRBOX2_e, NULL, NULL);
    }

    dComIfGp_evmng_create(); //Event manager from loaded Stg_00 archive
}
```

In this part, the game loads everything from the `stage.dzs` of the loaded stage archive `Stg_00`, which is with BiTE the Title Screen `F_SP102`. It decides what room to load and the Title Screen only got a single room archive that is also loaded - `R00_00`. The environmental actors from `dKankyo_create`, I have not looked into but there are definitely effects both the stage name and the Stage archive can influence if you experiment enough with BiTE.

If you follow the code's chains, it eventually also continues to load the particular `room.dzs` of `R00_00`. This now spawns everything part of the Title screen relevant to its layer. All of the actors and even Link's Spawn Points get applied here. This covers everything mostly technical about the stage creation of BiTE.

### Stage Properties

The stage string sets other properties hardcoded to the `Current Stage`. The game ignores the fact that the `Current Stage` and the `Stg_00` archive do not match and still applies its usual stage properties to the stage. There are a lot of them and not all are thoroughly documented, most are inside the stage archives themselves. The examples we do know of are the following:

- Lighting (`dKankyo_create()` in [dStage_Create](/posts/back-in-time-equipped#phase_4-initialize-everything-and-spawn-actors))
- Map Region (`dComIfGp_calcNowRegion` in [dComIfGp_calcNowRegion](/posts/back-in-time-equipped#phase_4-initialize-everything-and-spawn-actors))
- Music ([phase_01](/posts/back-in-time-equipped#phase_01-audio))
- Audio Banks ([phase_01](/posts/back-in-time-equipped#phase_01-audio))
- Epona Speed Dashing Speed
- Epona Spur Presence (Can press A to speed up or not)
- Stage Layer (Including Twilight State) (see [Layer Impact](/posts/back-in-time-equipped#layers-impact))

There are a lot of things the game does check the current loaded stage archive `Stg_00` for. These include:

- Lighting as well
- particles set ([phase_2](/posts/back-in-time-equipped#phase_2-particles))
- message group ([message flow arc in phase_4](/posts/back-in-time-equipped#phase_4-initialize-everything-and-spawn-actors))
- stage and map type (For the Title Screen it is Overworld)
- Sky model ([in dStage_Create](/posts/back-in-time-equipped#phase_4-initialize-everything-and-spawn-actors))
- Wolf Dashing Speed
- Area Region Flags (from [phase_1_0](/posts/back-in-time-equipped#phase_1_0) in `stage.dzs`. The Title Screen's uses **Hyrule Field**)
- Room table (So only room 0 for the Title Screen)

A Save Room with room 0 will always spawn everything of the Title Screen's Room 0. That includes everything part of its assets in the disc including geometry, actors, spawn points, etc. It helps to take a look at the [Ultimate Spreadsheet](https://docs.google.com/spreadsheets/d/1k0NTuDiIaNBX5rRj13oLQvTntA9qR1p7i3H6dElabPg/edit?gid=1925966188#gid=1925966188&range=A8650) which holds information to pretty much everything the stage assets hold.

## Spawn point information

To understand where the game attempts to spawn Link, we need to understand how the spawn point in this game works. When you boot up the game or reset the game, the save information will set three variables for the save point information. 

First is the variable of the stage we are in. The default one is stage `F_SP108` *South Faron Woods*. The second variable is the room we are currently in of that stage. The default of that is `1` *Faron Spring*. 

The third variable is the spawn point. This game doesn't save the coordinates of where you are standing but instead uses points that set specific coordinates and properties to Link when spawning or respawning on the map. The default of that is set to `0` in that case. With all of this information combined, this determines the exact location Link should spawn in.

### Updating Saving Information

To update the save point information, the `Savmem` actor must be present. This actor updates those mentioned variables every frame if present and it's switch conditions are met (e.g. beating a dungeon). The stage point and room being updated to is determined by the parameters of that savmem actor, while the stage name is also saved with the value of the `Current Stage` name. If two or more `Savmem` actors are present, then the latest spawned in by the disc updates save info in every frame (see [Adam Glitch](/posts/city-in-the-sky-save-warp-malfunction-adam-glitch)).

Since this actor needs to be present, there are limited save locations we can use relying on the `Savmem` actors the developers gave us access to in the game assets.

The Title Screen stage does not have a `Savmem` actor. Since we can load its stage assets with a different stage name, it could have had the possibility to update the save point with our current stage name, then we could have essentially applied these spawn points to their stages.

## Working Save Files

After the initialization is done, the game attempts to spawn Link on the Title Screen map `F_SP102` with the save point information of the save file that got selected. There are of course several cases that the game doesn't load which is a *crash*. This section goes over all the things to keep in mind for the save files that do or do not work.

### Save Room

The assets of the Title Screen map `F_SP102` consists of only has one room. That one is Room `0`. If the save information tries to spawn Link in a room that is not `0` it will result in an infinite load since no assets of another room number exist in the stage asset files.

### Save Point

If our save location is in room `0` that said room has save points. The save information has to have a save point that exists on the title screen map since those only set Link's properties and coordinates. 

The title screen has 10 spawn points. Those are: 

 - `0`, `1`, `3`: Spawn on top of Epona
 - `2`, `4`, `5`: Spawn without Epona

 - `20`         : Defeated King Bulblin Cutscene *Warp Kakariko*
 - `53`         : Mirror Chamber Cutscene *Warp Mirror Chamber*
 - `100`        : Demo Movie and Spawn on top of Epona
 - `101`        : Credits

*Note*: each of these spawn points has coordinates and angle to spawn Link at. For simplicity and simply because the position is quite irrelevant, I did not mention those here.

The spawn points are grouped in different ways depending on how they attempt to spawn Link. The spawn points on top of Epona and without Epona let us play on the title screen itself with its given layers.

For the other spawn points that are specific cutscenes on the title screen, some parts of cutscenes play. After spawning in that area and fading to black, the next cutscene plays. Since the way we spawn is just the basic fade in - fade out, the cutscene on the map itself doesn't play but only the part after. We can't move at all.

### Layers impact

Layers determine the current actors present on the map. Depending on the point we spawn in, the layer can still determine if the actors present can result in a crash or not.

The cutscene spawn points `20`, `53`, and `101` can all spawn Link on all the layers. The demo movie one for spawn `100` is the only exception as it needs the `demo00` actors of it present on the map for the transition. Those only seem to exist on layers `0`, `8`, and `10`.

The spawn points `0`, `1`, `3`, `100`, can only spawn Link on layers Epona is part of the actor list. Those working layers are `0`, `4`, `8` and `10`. The other spawn points that don't spawn Epona work on all layers.

Most of the layers are unused and have only the basic actors on them. Some have different environments and lighting as they are used for cutscenes (like Layer 9 and 10). The only Actors present are the basic ones for most. Layers that do have a big impact when spawning without a cutscene spawn point are the layers 0, which start the first phase of the King Bulblin Fight, and layer 4, which starts the second phase of the King Bulblin Fight. 

For the King Bulblin Cutscenes you spawn in, the game always tries to spawn Epona. If the Epona Stolen flag is set and the Epona Tamed flag is not, this will also result in a crash. For the spawns on top of Epona the stage will simply not load and for the spawns without Epona, it results in a *hard crash*

### BiTE Table

The following docs sheet is a BiTE table with all of the Savmem actors in this game and their effect on BiTE. You can find this table [here](https://docs.google.com/spreadsheets/d/10ZdCaT4K8wJuyZq5h7zyE9oFPRec25KMXjiXrsBeB9Q)

To read it, in the first column it mentions the Stage, in the second column the Room, in the third the Savepoint, in the fourth the description of what happens, in the fifth the conditions for the actor to change your save information and in the 6th certain notes. The Savepoint can look something like this `Global: 00->00`. The Global mentioned in this is the layer. The Savmem actor can either be present in a specific layer or in all layers which then is Global. The second value is the Room and the third is the spawn point.

As you can see in this table, there are no valid save points that lead to any of those cutscene spawn points. If they existed, early desert or even a credits warp would be possible. The only saves we can make use of are ones that spawn in the King Bulblin fight.

Spawn point `100` which is the demo movie might be possible to be reached but has not been experimented with yet. The Spawn point exists in Upper Zora's River in a Layer that doesn't have Epona, however Savmem actors conditions only need to activate in a certain layer, they only get overwritten from other Savmem actors. With [Fanadi Save Lock](/posts/castle-town-fanadi-save-locking) it might be possible to update the Layer and save the game afterwards. Loading the Title Screen demo however is quite useless.

## King Bulblin Fight

Once a file has been selected where its stage has the Layer 0, we spawn in with the King Bulblin fight and his cutscene starts. When skipping the cutscene, we are using a stage exit point that leads to `F_SP102` meaning the typical desync will stop and the fight plays out like normal. The difference is that we do have all of our equipment and flags from the selected save file. We can even spawn into the fight as wolf, that won't crash.

If we have Layer 4 on the stage, then as mentioned before, the second Phase starts. Here as well, we can skip the cutscene to have the same exit effect to stage `F_SP102` so the stage assets and name are not desynced.

With the Boss Flag active, these cutscenes won't play out at all, so you are forced regardless to play the fight out unless you void.

After beating the second phase of the fight, we end up in Kakariko Village. For speedruns or certain routes this is useful because that is another method to reach this area early.

### Bridge

Interestingly, the event flag `0x0A` on offset `0x20` has impact on BiTE. When the bridge piece is stolen after blowing up the rocks on the path to Lanayru, that flag is set and this bridge piece is also gone from the title screen map. This does have an impact on the second phase of the King Bulblin fight because that means that it can't be completed without a Bow, since King Bulblin just rides into the void.

What is more interesting though is that the event flag `0x0F` on offset `0x08`, which warps the bridge piece back, does not have an impact on the title screen map. The bridge is still gone.

### Not Skipping the King Bulblin Cutscene

In case the cutscene of the King Bulblin fight is not skipped, the game does not properly update the stage and still has the [stage properties](/posts/back-in-time-equipped#stage-properties) of the stage, the save from BiTE was used on. So as previously mentioned, the music or Epona's speed modifier can change if your BiTE save is in Faron. It is still possible to beat the fight with such a slow Epona but it is definitely much more annoying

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