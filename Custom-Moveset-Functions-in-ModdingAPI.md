# Custom Moveset Functions
This list isn't really big but...
- [Enable/Disable BGM](#disableenable-bgm)
- [Switch Moveset Function](#switch-moveset-function)
- [Action Cancel Function](#action-cancel-function)
- [Add Condition Param](#add-condition-param)
- [Change Stage Function](#change-stage-function)
## Disable/Enable BGM 
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 1)

This is custom function for disabling and enabling BGMs, really useful in case if you want to add custom BGMs during some cutscenes.

Change Param 2 value for enabling/disabling BGM:
- 0 - Disable
- 1 - Enable

## Switch Moveset function
> (253 = ME_MOT_UPGRADE)

With ModdingAPI I changed code for switching moveset. Right now you can switch between this prm entries:
1. prm_upgrade01
2. prm_upgrade02
3. prm_upgrade03
4. prm_boss01
5. prm_boss02
6. prm_boss03
7. prm_boss04

This prm entries you can use in same order with param 1 value.
You can add them with **Character Moveset Editor** in NSC Toolbox.

## Action Cancel function
> (25 = ME_SPTYPE_ACT_CANCEL_ON)

With ModdingAPI I added additional types for cancelling actions (param 1).

Default values:
- 1 = JUMP CANCEL
- 2 = ???
- 3 = DASH CANCEL
- 4 = COMBO CANCEL
- 5 = GRAB CANCEL
- 6 = JUTSU CANCEL
- 7 = ???
- 8 = ULTIMATE JUTSU CANCEL
- 9 = WALK
- 10 = JUTSU/COMBO CANCEL
- 11 = ???
- 12 = COMBO, JUTSU, ULTIMATE JUTSU, JUMP, SHURIKEN, GRAB, BLOCK, WALK, DASH CANCEL
- 13 = ???
- 14 = SHURIKEN CANCEL
- 15 = ???

Additional values:
- 16 = COMBO, JUTSU, ULTIMATE, JUMP, GRAB, DASH CANCEL
- 17 = SHURIKEN, JUTSU, ULTIMATE, JUMP, GRAB, DASH CANCEL
- 18 = GRAB, SHURIKEN, JUTSU CANCEL
- 19 = COMBO, JUTSU, ULTIMATE, JUMP, SHURIKEN, GRAB, DASH CANCEL

## Add Condition Param
> (121 = ME_ADD_CONDITION_PARAM)

With ModdingAPI I added setting for applying status to player

Change Param 2 value for applying condition:
- 0 - Opponent
- 1 - Player

## Change Stage Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 2)

With ModdingAPI I added function for changing in-game stage in real time.

Use stage name for **String param** like "STAGE_SI33A".

Change Param 2 value for changing stage:
- 0 - Change on new stage
- 1 - Change on default stage