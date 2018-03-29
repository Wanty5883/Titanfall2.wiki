# Table of contents
* [Preparation](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#preparation)
* [Unpacking](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#unpacking)
* [Editing](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#editing)
  * [LSTAR](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#lstar)
    * [LSTAR example]()
  * [Charge Rifle](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#charge-rifle)
    * [Charge Rifle example]()
  * [Northstar Railgun](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#northstar-railgun)
    [Northstar Railgun example]()
  * [Ion Splitter Rifle](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#ion-splitter-rifle)
    * [Ion Splitter Rifle continuous heat effect]()
    * [Ion Splitter Rifle example]()
* [Repacking](https://github.com/Wanty5883/Titanfall2/wiki/Weapon-Heat-Color#repacking)


# Preparation
In this guide you will have to edit vmt files. I would recommend you to use the software [VTFEdit](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#tools) to edit them. You can use text editor for that such as Atom, NotePad++, VIM and many other ones would work fine.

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
To edit the following weapon heat effect you need to find their .vmt files. Further in this guide you will find the different file locations and details about what modifications can be done.

You can edit the heat color, [here](https://github.com/Wanty5883/Titanfall2/wiki/Color-&-Texture-Info#layercolor) more information about color and how to edit the way you like.

You can change the heat effect texture to any other texture in the game. Some texture would work, some wouldn't look good and some other texture would just not work. More info [here](https://github.com/Wanty5883/Titanfall2/wiki/Color-&-Texture-Info#texture2--basetexture) how to edit the texture value.

## LSTAR
For editing lstar heat effect, go to this location
> \materials\models\weapons\lstar

Open the file *`lstar_heat_charge.vmt`* and refer to the different info provided

### LSTAR example
I made a little video that show off different heat color [here](https://www.youtube.com/watch?v=XskIpdwQg9s)


## Charge Rifle
For editing charge rifle heat effect, go to this location
> \materials\models\weapons\defender

Open the file *`defender_charge.vmt`* and refer to the different info provided

### Charge Rifle example
[Here](https://gfycat.com/SomberUnrulyCricket) little example.


## Northstar Railgun
For editing Northstar railgun heat effect, go to this location.

> \materials\models\weapons_r2\titan_plasma_railgun

Open the file *`titan_sniper_charge_fx.vmt`* and refer to the different info provided

### Northstar Railgun example
[Here](https://gfycat.com/UnlawfulCompetentFairybluebird) a little example


## Ion Splitter Rifle
For editing Splitter Rifle heat effect, go to this location.

> \materials\models\weapons\titan_particle_accelerator

Open the file *`titan_particle_accelerator_heat_charge.vmt`* and refer to the different info provided.

As additional information given above in this guide, you may know that the Splitter Rifle don't have heat effect by default in the game. However Respawn did created a heat effect for it, but for some reason they did disable this effect. By editing the following instruction you will enable the heat effect.

This are the default value you will have. When you have this `//`, the file interprets all character after as a comment, meaning it won't affect the game. That's usually used as note when you have large file.
```
//Get the Fraction of ammo left
//"ClipAmmoFraction"
//{
//	"resultVar" "$ClipAmmoFraction"
//}
```
That's the line you need to uncomment. Be sure to not uncomment `//Get the Fraction of ammo left`.
```
//Get the Fraction of ammo left
"ClipAmmoFraction"
{
	"resultVar" "$ClipAmmoFraction"
}
```
After doing this the heat effect is now enable on the Splitter Rifle.

### Ion Splitter Rifle continuous heat effect
On the Splitter Rifle is possible to get continuous heat effect.

I would recommend thoose heat effect texture who look really nice on the Splitter Rifle.
* `particle\energy\energy_burn_loop`
* `particle\blood\blood_anim_spray`
Then change the following values, they are my own sample. Do not copy paste this code block in your VMT file, the value in this code block are only the edited values, make sure to replace each one of them into your material file.
```
"$texture2" "particle\energy\energy_burn_loop"
$allowoverbright 3 //Increase the brightness of the heat effect

$layercolor2 "[2 0 2]" //Pink

"texturescrollrate" "-0.20"
"texturescale"	.50

//invert the fraction
"Multiply" //This value make the heat effect continuous
{
	"srcVar1" "$one"
	"srcVar2" "$ClipAmmoFraction"
	"resultVar" "$alpha"
		}
```

### Ion Splitter Rifle example
[Here](https://gfycat.com/ImprobableGrimCamel)


# Repacking
[How to repack VPK files proprely ?](https://github.com/Wanty5883/Titanfall2/wiki/General-Info#how-to-repack-vpk-files-proprely-)

After following step by step the previous link

Rename pak000_000.vpk _to_ **client_mp_common.bsp.pak000_000.vpk**

Rename pak000_dir.vpk _to_ **englishclient_mp_common.bsp.pak000_dir.vpk**

Place both of the renamed files back into your game directory and then launch Titanfall 2. You should be able to see your new crosshair!

> Origin Games\Titanfall2\vpk\