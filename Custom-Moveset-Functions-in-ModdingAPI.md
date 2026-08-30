# Custom Moveset Functions
1. [Enable/Disable BGM](#disableenable-bgm)
2. [Change Stage Function](#change-stage-function)
3. [Change Skill Function](#change-skill-function)
4. [Change Animation Speed Function](#change-animation-speed-function)
5. [Change Animation Timed Speed Function](#change-animation-timed-speed-function)
6. [Play Blur Function](#play-blur-function)
7. [Change FOV Function](#change-fov-function)
8. [Change Walk Speed Function](#change-walk-speed-function)
9. [Change Jump Height Function](#change-jump-height-function)
10. [Set Player Param Function](#set-player-param-function)
11. [Change Player Param Function](#change-player-param-function)
12. [Set Player Visibility Function](#set-player-visibility-function)
13. [Enable D-Pad Animation Function](#enable-d-pad-animation-function)
14. [Enable Control Function](#enable-control-function)
15. [Disable Control Function](#disable-control-function)
16. [Change Control Timed Function](#change-control-timed-function)
17. [Set Awakening Action Charge](#set-awakening-action-charge)
18. [Color Convert](#color-convert)
19. [HUD Control](#hud-control)
20. [Play IA Scene](#play-ia-scene)
21. [Change Camera Algorithm](#change-camera-algorithm)
22. [Play PL_ANM](#play-pl_anm)
23. [Play Action](#play-action)
24. [Play Face Animation](#play-face-animation)
25. [Play Face Animation Timed](#play-face-animation-timed)
26. [Play Voice String](#play-voice-string)
27. [Start Deflect](#start-deflect)
28. [Stop Deflect](#stop-deflect)
29. [Switch Projectiles Target](#switch-projectiles-target)

# Updated Vanilla functions
1. [Switch Moveset Function](#switch-moveset-function)
2. [Action Cancel Function](#action-cancel-function)
3. [Add Condition Param](#add-condition-param)

***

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
- 2 = NINJA MOVE
- 3 = DASH CANCEL
- 4 = COMBO CANCEL
- 5 = GRAB CANCEL
- 6 = JUTSU CANCEL
- 7 = AWAKENING ACTION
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
- 0 - Enemy
- 1 - Player

## Change Stage Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 2)

With ModdingAPI I added function for changing in-game stage in real time.

Use stage name for **String param** like "STAGE_SI33A".

Change Param 2 value for changing stage:
- 0 - Change on new stage
- 1 - Change on default stage


## Change Skill Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 3)

This function will let you change jutsu index.

Change Param 2 for selecting jutsu:
- 0 - Jutsu 1
- 1 - Jutsu 2
- 2 - Ultimate Jutsu

Change Param 3 for selecting jutsu's index:
- 0-5 for Jutsu 1 and Jutsu 2
- 0-3 for Ultimate Jutsu


## Change Animation Speed Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 4)

This function will let you change animation speed for characters.
We already have function for that in game, but this function working a lil bit smoother comparing to vanilla function.

Change Param 2 for selecting character:
- 0 - Player
- 1 - Enemy

Change Param 4 for changing speed.
- 1.0f is default speed.


## Change Animation Timed Speed Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 5)

This function doing same thing as previous function but for specific duration. It works for player and for enemy!

Change Param 2 for selecting character:
- 0 - Player
- 1 - Enemy

Change Param 3 for changing duration.
- 1 is equal to 1 frame.

Change Param 4 for changing speed.
- 1.0f is default speed.

## Play Blur Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 6)

This function does nothing special but playing blur effect which you can see in Storm 4 during armor break. It also freezes game during that blur.

## Change FOV Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 7)

This function will let you change camera FOV in game.

Change Param 4 to change camera FOV.
- -1.0f is default FOV.

## Change Walk Speed Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 8)

This function can be useful if you making moveset with different states, if you want to keep walk speed always same, its better to edit in DuelPlayerParam itself.

Change Param 4 to change walk speed.
- 1.0f is default speed.

## Change Jump Height Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 9)

This function will let you change jump height.

Change Param 4 to change jump height.
- 1.0f is default height.


## Set Player Param Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 10)

This function will let you set character parameters.

Change Param 2 for selecting parameters:
- 0 - Health
- 1 - Max Health
- 2 - Chakra
- 3 - Max Chakra
- 4 - Substitution Jutsu Bar
- 5 - Max Substitution Jutsu Bar

Change Param 3 for selecting character:
- 0 - Player
- 1 - Enemy

Change Param 4 for setting parameter value:
- Default value is 100.0f

Max Health, Chakra and Sub also changing current health, chakra and sub to avoid bugs in game.

## Change Player Param Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 11)

This function will let you change character parameters.

Change Param 2 for selecting parameters:
- 0 - Health
- 1 - Max Health
- 2 - Chakra
- 3 - Max Chakra
- 4 - Substitution Jutsu Bar
- 5 - Max Substitution Jutsu Bar

Change Param 3 for selecting character:
- 0 - Player
- 1 - Enemy

Change Param 4 for changing parameter value:
- Your value will be added to current value.

Max Health, Chakra and Sub also changing current health, chakra and sub to avoid bugs in game.


## Set Player Visibility Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 12)

This function works pretty similar to ME_ENEMY_DISP_OFF function, but it keep your controls. This function just hiding model itself.

Change Param 2 value for applying effect:
- 0 - Invisible
- 1 - Visible


## Enable D-Pad Animation Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 13)

This function will let you to enable Kaguya's D-Pad animation during normal state of character.

Change Param 2 value for applying effect:
- 0 - Disable
- 1 - Enable


## Enable Control Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 14)

This function will let you enable actions after disabling them.
> This wont let you get ultimate jutsu in awakening or bring back tilt with chakra syuriken cuz controls were completely removed.

Change Param 2 for selecting character:
- 0 - Player
- 1 - Enemy

Change Param 3 for selecting action:
- 0 - PL_ANM_ATKs
- 1 - Ultimate Jutsu
- 2 - Jutsu 1 and Jutsu 2
- 3 - PL_ANM_PRJs
- 4 - Grab
- 5 - Substitution Jutsu
- 6 - Guard
- 7 - Chakra Load
- 8 - Movement controls and chakra
- 9 - Jump
- 10 - Ninja Movement
- 11 - Air Dash
- 12 - Land Dash
- 13 - D-pad Items (not actions)
- 14 - Leader Switch
- 15 - Awakening
- 16 - Supports
- 17 - Counter Attack
- 18 - Chakra Shurikens (PL_ANM_PRJ_CHA_LAND)
- 19 - Tilt (PL_ANM_ATK_FAR and PL_ANM_ATK_FAR_ANOTHER)

## Disable Control Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 15)

This function will let you disable actions.

Change Param 2 for selecting character:
- 0 - Player
- 1 - Enemy

Change Param 3 for selecting action:
- 0 - PL_ANM_ATKs
- 1 - Ultimate Jutsu
- 2 - Jutsu 1 and Jutsu 2
- 3 - PL_ANM_PRJs
- 4 - Grab
- 5 - Substitution Jutsu
- 6 - Guard
- 7 - Chakra Load
- 8 - Movement controls and chakra
- 9 - Jump
- 10 - Ninja Movement
- 11 - Air Dash
- 12 - Land Dash
- 13 - D-pad Items (not actions)
- 14 - Leader Switch
- 15 - Awakening
- 16 - Supports
- 17 - Counter Attack
- 18 - Chakra Shurikens (PL_ANM_PRJ_CHA_LAND)
- 19 - Tilt (PL_ANM_ATK_FAR and PL_ANM_ATK_FAR_ANOTHER)

## Change Control Timed Function
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 16)

This function will let you disable actions for specific duration.

Change Param 2 for selecting character:
- 0 - Player
- 1 - Enemy

Change Param 3 for selecting action:
- 0 - PL_ANM_ATKs
- 1 - Ultimate Jutsu
- 2 - Jutsu 1 and Jutsu 2
- 3 - PL_ANM_PRJs
- 4 - Grab
- 5 - Substitution Jutsu
- 6 - Guard
- 7 - Chakra Load
- 8 - Movement controls and chakra
- 9 - Jump
- 10 - Ninja Movement
- 11 - Air Dash
- 12 - Land Dash
- 13 - D-pad Items (not actions)
- 14 - Leader Switch
- 15 - Awakening
- 16 - Supports
- 17 - Counter Attack
- 18 - Chakra Shurikens (PL_ANM_PRJ_CHA_LAND)
- 19 - Tilt (PL_ANM_ATK_FAR and PL_ANM_ATK_FAR_ANOTHER)

Change Param 4 for setting duration in seconds.

## Set Awakening Action Charge
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 17)

This function will let you change charge of every awakening action.

Change Param 2 for selecting character:
- 0 - Player
- 1 - Enemy

Change Param 3 for selecting awakening action:
- 0 - All Actions
- 1 - Up Action
- 2 - Down Action
- 3 - Left Action
- 4 - Right Action

Change Param 4 for setting charge of action:
- Default value is 100.0f

## Color Convert
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 18)

This function will let you use "color convert" fcurve through prm.

Change Param 2 for enabling/disabling filter:
- 0 - Disable
- 1 - Enable

Change Param 3 for selecting filter mode:
- 0 - Black and White
- 1 - Negative
- 2 - b/w + negative
- 3 - b/w + color filter
- 4 - b/w + negative + color filter

Change Param 4 for opacity of filter

Change String Param for changing color of screen:
for example, get hex color (e.x #E660B0), convert it from hex to decimal (from #E660B0 you will get "15098032") and write that value in string param to get color.

## HUD Control
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 19)

This function will let you disable/enable HUD in game.

Change Param 2  to select mode:
- 0 - Auto (disable/enable automatically)
- 1 - Disable
- 2 - Enable

## Play IA Scene
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 20)

This function will let you play QTE scenes from story mode in free battle./n/n

Change String Param on IA Scene name to play it, for example "na_0020_000" or "d04_020".

## Change Camera Algorithm
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 21)

This function will let you restore camera functionality after playing IA Scene.

No params required.

## Play PL_ANM
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 22)

This function will let you play any PL_ANM in game.


Change String Param to select PL_ANM, for example "ATK01", "ATK_FAR00", "SKL01_ACT_1".

## Play Action
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 23)

This function will let you play any action in game.

Change Param 2 to select player:
- 0 - Player
- 1 - Enemy

Change Param 3 to select action id.

Change String Param to select PL_ANM, for example "ATK01", "ATK_FAR00", "SKL01_ACT_1".
If String Param is empty, it will use default PL_ANM entry for selected action.


## Play Face Animation
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 24)

This function will let you play any animation on top of another animation.

Change String Param to select PL_ANM with face animation, for example "FACE_SPEAK", "ATK_FAR00", "SKL01_ACT_1".

Change Param 2 to select player:
- 0 - Player
- 1 - Enemy

## Play Face Animation Timed
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 25)

This function will let you play any animation on top of another animation.

Change String Param to select PL_ANM with face animation, for example "FACE_SPEAK", "ATK_FAR00", "SKL01_ACT_1".

Change Param 2 to select player:
- 0 - Player
- 1 - Enemy

Change Param 3 to set duration in frames.

## Play Voice String
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 26)

This function will let you play voice line using string (if it can't find voice line, it will use first voice line from pl file).

Change String Param to select voice line, for example: "S_PL_ATK_cmn_vS_rv", "S_PL_ATK_cmbUp", "S_PL_etc_a" and etc.

Change Param 2 to select player:
- 0 - Player
- 1 - Enemy


## Start Deflect
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 27)

This function will let you deflect projectiles which will hit you back to sender.


## Stop Deflect
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 28)

This function will let you stop effect of "Start Deflect" function.

## Switch Projectiles Target
> (236 = ME_ENEMY_DISP_OFF, Param 1 = 29)

This function will let you change owner of active enemy projectiles.

