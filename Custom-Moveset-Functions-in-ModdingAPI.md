# Custom Moveset Functions
This list isn't really big but...
- [Enable/Disable BGM](#disablingenabling-bgm-236--me_enemy_disp_off-param-1--1)
- [Changed Switch Moveset function](#upgrade-function-253--me_mot_upgrade)
## Disabling/Enabling BGM (236 = ME_ENEMY_DISP_OFF, Param 1 = 1)
This is custom function for disabling and enabling BGMs, really useful in case if you want to add custom BGMs during some cutscenes.

Change Param 2 value for enabling/disabling BGM:
- 0 - Disable
- 1 - Enable

## Upgrade function (253 = ME_MOT_UPGRADE)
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
