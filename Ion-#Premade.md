# Preparation
Navigate to your folder and find this VPK file:
> Origin Games\Titanfall2\vpk\

Copy these file and paste them in an empty folder somewhere else:
* englishclient_mp_common.bsp.pak000_dir.vpk
* client_mp_common.bsp.pak000_000.vpk

You will need the Titanfall VPK Tool, the program which will allow you to open and repack Titanfall VPK files. [Here](https://github.com/Wanty5883/Titanfall2/wiki/General-Info)


# Unpacking
Now that these files have been backed up and everything installed. Navigate to your game folder and open this file:
> Origin Games\Titanfall2\vpk\englishclient_mp_common.bsp.pak000_dir.vpk

[How to extract VPK's properly ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-extract-vpks-properly-)


# Editing
Go to this location in your extracted folder
> \scripts\weapons

Open the file `mp_titanweapon_laser_lite` with your text editor.

## Example
[Here](https://gfycat.com/SickFlashyGermanshepherd) show off what do thoose values.

## Tracer
Laser shot tracer been changed to thoose values, more info about the tracers [here](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#tracer_effect), you can find on this link what are tracers, how to use them and all the different values you could change for.
```
"tracer_effect"                 "P_wpn_hand_laser_beam"
"tracer_effect_first_person"    "wpn_arc_cannon_beam"
```

## Impact
Laser shot impact is changed to thoose values, more infor about the impacts [here](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#impact_effect_table), you can find on this link what are impacts, how to use them and all the different values you could change for.
```
"impact_effect_table"		"exp_arc_ball"
```

## Sound
Changed laser shot sound aswell. Link for more info / guide will be added soon as they will be added to the wiki.
```
"fire_sound_1_player_1p"				"Weapon_ShoulderLaser_Fire_3P"
"fire_sound_1_player_3p"				"Weapon_ShoulderLaser_Fire_3P"
"charge_sound_1p"					"arc_cannon_charge"
"charge_sound_3p"					"Weapon_EnergySyphon_Charge_3P"
```

## Charge effect
Laser shot have charge effect values, link for more info / guide will be added soon as info will be added.
```
"charge_effect_1p"					"wpn_arc_cannon_charge_fp"
"charge_effect_3p"					"P_handlaser_charge"
```

## Muzzle flash
```
"fx_muzzle_flash_attach"				"wpn_muzzleflash_arc_cannon_fp"	// on titan in 3p, on weapon in 1p
```