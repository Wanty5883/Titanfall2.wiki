# Table of contents
* [Preparation](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#preparation)
* [Unpacking](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#unpacking)
* [Editing](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#editing)
  * [Config file name](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#config-file-name)
  * [tracer_effect](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#tracer_effect)
    * [Tracer example](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#tracer-example)
    * [Tracer values](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#tracer-values)
  * [projectile_trail_effect](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#projectile_trail_effect)
    * [Projectile example](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#projectile-example)
    * [Projectile value](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#projectile-value)
  * [impact_effect_table](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#impact_effect_table)
    * [Impact example](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#impact-example)
    * [Impact values](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#impact-value)
  * [fx_muzzle_flash_view](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-%23Effect#fx_muzzle_flash_view)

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

This folder containt the "config files" for the weapons. Edit thoose files at your own risk, if you get banned because you edit some important value don’t blame me.

This guide will cover value bellow the comment `// Effects` in thoose files. This guide will be large and covert lot of different value, so for an easier navigation refer to the **table of content**. Here is the part of the file we are looking for
```
// Effects
"tracer_effect"   							"P_wpn_tracer"
"tracer_effect_first_person"                  "P_wpn_tracer"
"vortex_absorb_effect"						"wpn_vortex_projectile_rifle_FP"
"vortex_absorb_effect_third_person"	   	"wpn_vortex_projectile_rifle"
"vortex_absorb_sound"						 "Vortex_Shield_AbsorbBulletSmall"
"vortex_absorb_sound_1P_VS_3P"				"Vortex_Shield_AbsorbBulletSmall_1P_VS_3P"
"projectile_adjust_to_gun_barrel"			 "1"

"fx_shell_eject_view"						 "wpn_shelleject_rifle_assault_FP"
"fx_shell_eject_world"						"wpn_shelleject_rifle_assault"
"fx_shell_eject_attach"				   	"shell"

"fx_muzzle_flash_view"						"wpn_muzzleflash_smg_FP"
"fx_muzzle_flash_world"		   			"wpn_muzzleflash_smg"
"fx_muzzle_flash_attach"	  				"muzzle_flash"
```
As you may noticed, for some weapon when you amp them (amped weapon) some effect change. Here what you should look For
```
{
	"is_burn_mod"		                "1"

	//FX
	"tracer_effect"   				   "P_wpn_tracer_BC"
	"tracer_effect_first_person"         "P_wpn_tracer_BC"
	"fx_muzzle_flash_view"			   "wpn_muzzleflash_smg_elec_FP"
	"fx_muzzle_flash_world"		  	"wpn_muzzleflash_smg_elec"
}
```
## Config file name
[Here](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-config-info#file-location)

## tracer_effect
Tracer effect are for **hitscan weapon only**, this function does not effect projectile based weapon. However, there is some exeption about that.
Find that code block to get where is the tracers code part.
```
"tracer_effect"   							  "P_wpn_tracer"
"tracer_effect_first_person"                    "P_wpn_tracer"
```
`tracer_effect` will effect the **overall game**, basically it will change the tracer particle of other player using the edited weapon (this is client side of course). `tracer_effect_first_person` will effect **you**. Depending of what you want to do, you can set different value between them. As I tested around, it could be very confusing or even have a bad impact on your game performance too many `tracer_effect` in too many different weapons. I personally rarely change it, I just change `tracer_effect_first_person` most of the time.
#### Tracer example
#### Tracer values


Value                         | Notes                         | e.g. |
----------------------------- | ----------------------------- | ---- |
**Classic**                   | |
P_wpn_tracer                  | Default AR                    |
P_wpn_tracer_BC               | Default AR amped              |
P_wpn_tracer_pistol           | Default pistol                |
P_weapon_tracers_predator     | Default Legion                |
P_weapon_tracers_predator_alt | White trail, longer duration  |
weapon_tracers_shotgun        | Leadwall                      |
weapon_tracers_xo16           | Default chaingun              |
P_wpn_tracer_sniper           | Longbow DMR                   |
P_wpn_tracer_sniper_BC        | Amped Longbow DMR             |
**Electric**                  | |
P_wpn_tracer_pulse            | Default electric              |
P_wpn_tracer_xo16_elec        | Chaingun electric             |
**Beam**                      | |
P_wpn_hand_laser_beam         | Laser shot                    |
P_wpn_defender_beam           | Charge rifle                  |
P_wpn_defender_beam_burn      | Amped Charge rifle            |
P_wpn_monarch_beam_v1         | Syphon default mode           |
P_wpn_monarch_beam_v2         | Syphon varient                |
**Unknown**                   | I have to test them           |
weapon_tracers_vortex         | Vortex shield                 |
weapon_tracers_vortex_mod     | Vortex shield                 |
P_wpn_tracer_sniper           | Not used by railgun           | Railgun
weapon_tracers_40mm           | Have to test                  | Thermite launcher
P_wpn_hand_laser_beam_BC      | Have to test                  | Monarch & laser shot

## projectile_trail_effect
Projectile trail effect are for **projectile weapon only**, this function does not effect hitscan based weapon.
Find that code block to get where is the tracers code part.
```
"projectile_trail_effect_0" 					"P_projectile_lstar"
```
You can have different value between normal and amped mode on each weapon config file.
#### Projectile example


#### Projectile value
Value                         | Notes                         | e.g. |
----------------------------- | ----------------------------- | ---- |
**Classic**                   |                               |
P_titan_sniper1               | Railgun uncharged             |
P_titan_sniper2               | Railgun halfcharged           |
P_titan_sniper3               | Railgun full charged          |
P_wpn_tracer_sniper           | Railgun (disable by default)  |
P_FlightCore_trail            | Flight course                 |
weapon_40mm_projectile        | 40MM                          |
P_SalvoCore_trail             | Salvo core / cluster          |
P_Rocket_Mortar               | Mortar (frontier defense)     |
P_leadwall_proj               | Leadwall                      |
P_mastiff_proj                | Mastiff                       |
P_mastiff_proj_amp            | Mastiff Amped                 |
wpn_grenade_frag_mag          | Spitfire                      |
wpn_grenade_frag_mag_burn     | Spitfire Amped                |
garand_trail_smoke            | DMR (not used by default)     |
P_doubletake_proj             | Double Take                   |
weapon_kraber_projectile      | Kraber                        |
weapon_kraber_projectile_burn | Kraber Amped                  |
P_proj_predator_alt_pwr       | Red projectile                |
wpn_grenade_frag_blue	      | Blue projectile		      |
wpn_grenade_sonar	      | Orange sonar		      |
wpn_grenade_sonar_titan       | Orange titan sonar            |
**Electric** | |
P_wpn_arcball_trail           | Arc launcher                  |
P_wpn_arcball_trail_amp       | Arc launcher Amped            |
**Energy** | |
P_projectile_lstar            | LSTAR                         |
P_projectile_lstar_burn       | LSTAR Amped                   |
P_projectile_TPA              | Particle accelerator          |
P_plasma_proj_LG_DLight       | EPG                           |
P_plasma_proj_LG_amp          | EPG Amped                     |
P_plasma_proj_MD              | Cold War                      |
P_plasma_proj_MD_amp          | Cold War Amped                |
P_projectile_turretplasma_mega| Red projectile                |
P_plasma_proj_SM              | Drone in FD                   |
**Fire** | |
P_wpn_meteor_trail            | Thermite launcher             |
P_xo_meteorWave_trail         | Flame core trail              |
P_grenade_thermite_trail      | Firestar		      |
**Smoke** | |
Rocket_Smoke_Small_Titan      | Rocket launcher               |
Rocket_Smoke_SMALL_Titan_2    | Electric smoke                |
Rocket_Smoke_SMALL_Titan_mod  | Rocket launcher               |
Rocket_Smoke_Small_Titan_s2s  | From single player            |
P_meteor_trap_trail           | Scorch trap smoke             |
Rocket_Smoke_SMR              | SMR                           |
Rocket_Smoke_SMR_burn         | SMR Amped                     |
Rocket_Smoke_Large            | Rocket Launcher               |
Rocket_Smoke_Large_burn       | Rocket Launcher Amped         |
wpn_grenade_frag_softball     | Softball                      |
wpn_grenade_frag_softball_burn| Softball Amped                |
**Unknown** | |
P_wpn_laserTrip_trail         | Laser trip wire               |
wpn_grenade_sonar_titan_AMP   | Orange titan sonar            |
wpn_grenade_TT	       	      | Related to gunship	      |
wpn_grenade_TT_mag	      | Related to gunship	      |
wpn_grenade_TT_activate       | Related to Schorch            |
P_dragonsbreath_trail         | Leadwall and probably doublet |
P_arcTrap_light               | Arc trap from FD              |
test_projectile               | In mp_weapon_arena1(LSTAR)    |
P_sspectre_proj               | In mp_weapon_arena2           |
wpn_grenade_frag              | Frag grenade                  |
P_drone_launch_trail	      | Spectre spawner		      |

## impact_effect_table
Impact effect are for any weapon in the game, you can add it even if there is any by default
Find that code block to get where is the tracers code part.
```
"impact_effect_table" 							"titan_bullet"
```
You can have different value between normal and amped mode on each weapon config file.
Impact_effect_table accept other type of values, like tracers.
#### Impact example

#### Impact value
In comming

## fx_muzzle_flash_view
In comming


# Repacking
[How to repack VPK files proprely?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-repack-vpk-files-proprely-)

After following step by step the previous link

Rename pak000_000.vpk *to* **client_mp_common.bsp.pak000_000.vpk**

Rename pak000_dir.vpk *to* **englishclient_mp_common.bsp.pak000_dir.vpk**

Place both of the renamed files back into your game directory and then launch Titanfall 2. You should be able to see your new crosshair!
> Origin Games\Titanfall2\vpk\
