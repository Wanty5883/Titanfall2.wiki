# Crosshair
## Table of contents
* [Preparation](https://github.com/Wanty5883/Titanfall2/wiki/Crosshair/preparation)
* [Unpacking](https://github.com/Wanty5883/Titanfall2/wiki/Crosshair/unpacking)
* [Editing](https://github.com/Wanty5883/Titanfall2/wiki/Crosshair/editing)
  * [Crosshair Example](https://github.com/Wanty5883/Titanfall2/wiki/Crosshair/crosshair-example)
  * [Crosshair Value](https://github.com/Wanty5883/Titanfall2/wiki/Crosshair/crosshair-value)
  * [Config File Name](https://github.com/Wanty5883/Titanfall2/wiki/Crosshair/config-file-name)
  * [My Sample](https://github.com/Wanty5883/Titanfall2/wiki/Crosshair/my-sample)
* [Repacking](https://github.com/Wanty5883/Titanfall2/wiki/Crosshair/repacking)
## Preparation
Navigate to your folder and find this VPK file:
> Origin Games\Titanfall2\vpk\

Copy these file and paste them in an empty folder somewhere else:
* englishclient_mp_common.bsp.pak000_dir.vpk
* client_mp_common.bsp.pak000_000.vpk

You will need the Titanfall VPK Tool, the program which will allow you to open and repack Titanfall VPK files. [Here](https://github.com/Wanty5883/Titanfall2/wiki/General-Info)
## Unpacking
Now that these files have been backed up and everything installed. Navigate to your game folder and open this file:
> Origin Games\Titanfall2\vpk\englishclient_mp_common.bsp.pak000_dir.vpk

[How to extract VPK's properly ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-extract-vpks-properly-)
## Editing
Go to this location in your extracted folder
> \scripts\weapons

This folder containt the "config files" for the weapons. Edit thoose files at your own risk, if you get banned because you edit some important value don’t blame me.

Find that code block to get where is the crosshair code part.
```
active_crosshair_count                      “1”
rui_crosshair_index                         “0”

RUI_CrosshairData
```
From this part to the bottom of the *`RUI_CrosshairData`* bracket that's the part that we will edit together ! (finally getting into the interesting part !)

To change the crosshair, you have to change the *`ui`* with the one you want. You can find the value for the different crosshair in the game down bellow.

For example, change
> ui/crosshair_tri        to        ui/crosshair_alternator

That will change the classic AR / SMG (used on R201, CAR, R97...) to the Alternator crosshair.

Is possible to combine multiple crosshair at the same time, for that you need to duplicate *`Crosshair_1`* bracket and is value inside like this example
```
Crosshair_1
{
    “ui”                                     “ui/crosshair_plus”
    “base_spread”                            “0.0”
    Args
    {
        //isFiring weapon_is_firing
    }
}
```
Don't copy paste the value from this example, use the one you have in the edited file! Note that is also important to change that value to the amount of crosshair you want to combine `active_crosshair_count                      "2"`.

You can change the *`base_spread`* value to change the based size of the crosshair, this won't change the vector size but the distance between the center of the screen and the different parts of the crosshair. You can use positive or negative values
### Crosshair example
![](http://www.noskill.eu/wp-content/uploads/2017/09/Titanfall-2-09.02.2017-21.24.30.02-1024x576.png)
![](http://www.noskill.eu/wp-content/uploads/2017/09/Titanfall-2-09.02.2017-21.25.14.04-1024x576.png)
![](http://www.noskill.eu/wp-content/uploads/2017/09/Titanfall-2-09.02.2017-21.25.50.05-1024x576.png)
![](http://www.noskill.eu/wp-content/uploads/2017/09/Titanfall-2-09.02.2017-21.27.53.06-1024x576.png)
### Crosshair value
![](https://cdn.discordapp.com/attachments/414042852352458761/418224605870948365/Crosshair_list.PNG)
### Config file name
**__AR - Assault Rifle__**

Weapon name | File name
------------ | -------------
Carbine R-201C | mp_weapon_rspn101.txt
Carbine R-101C | mp_weapon_rspn101_og.txt
Hemlock BF-R | mp_weapon_hemlok.txt
V-47 Flatline | mp_weapon_winson.txt
G2A5 | mp_weapon_g2.txt

**__SMG__**

Weapon name | File name
------------ | -------------
Alternator | mp_weapon_alternator_smg.txt
CAR | mp_weapon_car.txt
R-97 | mp_weapon_r97.txt
Volt | mp_weapon_hemlock_smg.txt

**__Shotgun__**

Weapon name | File name
------------ | -------------
EVA 8 Auto | mp_weapon_shotgun.txt
Mastiff | mp_weapon_mastiff.txt

**__Sniper__**

Weapon name | File name
------------ | -------------
Kraber | mp_weapon_sniper.txt
Double Take | mp_weapon_doubletake.txt
Longbow DMR | mp_weapon_dmr.txt

**__LMG__**

Weapon name | File name
------------ | -------------
Devotion | mp_weapon_esaw.txt
Spitfire | mp_weapon_lmg.txt
L-STAR | mp_weapon_lstar.txt

**__Grenadiers__**

Weapon name | File name
------------ | -------------
EPG | mp_weapon_epg.txt
EM-4 Cold War | mp_weapon_pulse_lmg.txt
Sidewinder SMR | mp_weapon_smr.txt
Softball | mp_weapon_softball.txt

**__Pistol__**

Weapon name | File name
------------ | -------------
RE-45 Auto | mp_weapon_autopistol.txt
Wingman | mp_weapon_wingman.txt
Wingman Elite | mp_weapon_wingman_n.txt
P2016 | mp_weapon_semipistol.txt
Mozambique | mp_weapon_shotgun_pistol.txt
Smart Pistol | mp_weapon_smart_pistol.txt

**__Anti-Titan__**

Weapon name | File name
------------ | -------------
LG-97 Thunderbolt | mp_weapon_arc_launcher.txt
Archer | mp_weapon_rocket_launcher.txt
MGL | mp_weapon_mgl.txt
Charge Rifle | mp_weapon_defender.txt

**__Pilot Ordnance__**

Weapon name | File name
------------ | -------------
Firestar | mp_weapon_thermite_grenade.txt
Gravitystar | mp_weapon_grenade_gravity.txt
Satchel | mp_weapon_satchel.txt

**__Titan Weapon__**

Weapon name | File name
------------ | -------------
Northstar | mp_titanweapon_sniper.txt
Ion | mp_titanweapon_particle_accelerator.txt
Tone | mp_titanweapon_sticky_40mm.txt
Ronin| mp_titanweapon_leadwall.txt
Scorch | mp_titanweapon_meteor
Legion | mp_titanweapon_predator_canon.txt

**__Titan Core__**

Weapon name | File name
------------ | -------------
Northstar | mp_titanweapon_flightcore_rockets.txt
Ion | mp_titancore_lasercannon.txt
Tone | mp_titancore_salvo_core.txt

**__Titan Ordnance__**

Weapon name | File name
------------ | -------------
Northstar | mp_titanweapon_dumbfire_rockets.txt
Ion | mp_titanweapon_laser_lite.txt
Ronin | mp_titanweapon_arc_wave.txt
Scorch | mp_titanweapon_flame_wall.txt
Tone | mp_titanweapon_salvo_rockets.txt

### My sample
Here is a list of what I'm using personally. You can have a preview in the screenshots above [here](https://github.com/Wanty5883/Titanfall2/wiki/Crosshair/_edit#crosshair-example). Scroll to right side, there is a 3rd crosshair for some weapons.

Weapon         | Crosshair1              | Speard | Crosshair2             | Speard | Crosshair3              | Spread |
-------------- | ----------------------- | -----: | ---------------------- | -----: | ----------------------- | -----: |
**AR**
Carbine        | ui/crosshair_plus       | 0.0    | ui/crosshair_wingman_n | 0.0    | ui/crosshair_alternator | 0.0
G2A5           | ui/crosshair_plus       | -2.0   | ui/crosshair_wingman_n | 0.0    | ui/crosshair_alternator | 0.0
Hemlock        | ui/crosshair_plus       | -2.0   | ui/crosshair_wingman_n | 0.0    | ui/crosshair_alternator | 0.0
Flatline       | ui/crosshair_alternator | 1.5    | ui/crosshair_plus      | 0.0    | ui/crosschair_plus      | 0.0
**SMG**
Alternator     | ui/crosshair_plus       | 1.0    | ui/crosshair_shotgun   | 2.0    | ui/crosshair_wingman_n  | 0.0
CAR            | ui/crosshair_plus       | 0.0    | ui/crosshair_lstar     | 1.5    | ui/crosshair_wingman_n  | 0.0
R97            | ui/crosshair_plus       | 0.0    | ui/crosshair_shotgun   | 0.5    | ui/crosshair_wingman_n  | 0.0
Volt           | ui/crosshair_plus       | 2.0    | ui/crosshair_lstar     | 1.5    | ui/crosshair_wingman_n  | 0.0
**Shotgun**
EVA 8 Auto     | ui/crosshair_shotgun    | -4.0   | ui/crosshair_wingman_n | 0.0
Mastiff        | ui/crosshair_mastiff    | 0.0    | ui/crosshair_wingman_n | 0.0
**Sniper**
Kraber         | ui/crosshair_wingman_n  | 0.0
DMR            | ui/crosshair_wingman_n  | 0.0
Double Take    | ui/crosshair_wingman_n  | 0.0
**LMG**
Spitfire       | ui/crosshair_plus      | 0.0    | ui/crosshair_wingman_n | 0.0
Devotion       | ui/crosshair_plus       | 0.0    | ui/crosshair_wingman_n | 0.0
LTAR           | ui/crosshair_lstar      | 0.0    | ui/crosshair_wingman_n | 0.0
**Grenadier**
Sidewinder     | ui/crosshair_flight_core | 5.0   | ui/crosshair_wingman_n | 0.0
**Pistol**
RE-45          | ui/crosshair_plus       | -2.0   | ui/crosshair_wingman_n | 0.0
Wingman        | ui/crosshair_plus       | -0.25  | ui/crosshair_wingman_n | 0.0
Wingman Elite  | ui/crosshair_plus       | 0.0    | ui/crosshair_wingman_n | 0.0
P2K16          | ui/crosshair_plus       | 0.0    | ui/crosshair_wingman_n | 0.0
**Anti Titan**
Thunderbolt    | ui/crosshair_esmoke     | 0.0
Archer         | ui/crosshair_esmoke     | 0.0
**Titan Weapon**
Northstar      | ui/crosshair_charge_rifle | 10.0 | ui/crosshair_circle2_small | 0.0
Ion            | ui/crosshair_ion        | 0.0    | ui/crosshair_wingman_n | 0.0
Tone           | ui/crosshair_40mm       | 0.0    | ui/crosshair_wingman_n | 0.0
Monarch        | ui/crosshair_plus       | -0.5   | ui/crosshair_shotgun   | 0.0    | ui/crosshair_wingman_n | 0.0
**Titan Core**
Northstar      | ui/crosshair_tracker_rockets | 0.0
Ion            | ui/crosshair_circle2_small | 0.0. | ui/crosshair_wingman_n | 0.0
Ronin          | ui/crosshair_esmoke     | 0.0
**Titan offensive**
Northstar      | ui/crosshair_circle2    | 0.0

## Repacking
[How to repack VPK files proprely?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-repack-vpk-files-proprely-)

After following step by step the previous link

Rename pak000_000.vpk *to* **client_mp_common.bsp.pak000_000.vpk**

Rename pak000_dir.vpk *to* **englishclient_mp_common.bsp.pak000_dir.vpk**

Place both of the renamed files back into your game directory and then launch Titanfall 2. You should be able to see your new crosshair!
> Origin Games\Titanfall2\vpk\